# 在 Kubernetes 上部署 ZeroWeb

`kustomization.yaml` 是部署入口，包含命名空间、Secret、PVC、工作负载、Service 与 Gateway 路由。

## 前置条件

- Kubernetes 集群已安装 Gateway API CRD 与 Traefik，并提供名为 `traefik` 的 GatewayClass。
- Traefik 需暴露 Gateway 使用的 8000 端口（对应其 `web` entrypoint）。
- 集群提供默认 StorageClass，或为 `storage.yaml` 中的 PVC 指定 `storageClassName`。
- 节点可拉取 `ghcr.io/xezzon/*:latest`（仓库公开时无需额外凭证）。
- 可选：`default` 命名空间中有 OTLP Collector，用于接收 OpenTelemetry 数据。

## 创建 Secret

```bash
cp docs/k8s/zeroweb/secret.example.yaml docs/k8s/zeroweb/secret.yaml
# 替换 db-secret 与 zeroweb-root-password 中的占位值
```

JWT 密钥对建议用 openssl 生成，再创建 Secret：

```bash
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 \
  -out xezzon.github.io.secret.pem
openssl pkey -in xezzon.github.io.secret.pem -pubout \
  -out xezzon.github.io.public.pem

kubectl -n zeroweb create secret generic jwt-key \
  --from-file=xezzon.github.io.secret.pem \
  --from-file=xezzon.github.io.public.pem
```

文件名必须与 `ZEROWEB_JWT_ISSUER` 一致（默认 `xezzon.github.io`）。Secret 卷是只读的：文件名不匹配时，系统管理服务每次重启都会重新生成密钥对且无法落盘，所有已签发的 JWT 随之失效。

## 部署与验证

```bash
kubectl apply -k docs/k8s

kubectl -n zeroweb get pods -w
kubectl -n zeroweb rollout status statefulset/postgres
kubectl -n zeroweb rollout status deployment/zeroweb-service-admin

kubectl -n zeroweb get gateway,httproute
```

路由验证（返回 401/403 说明请求已经过 JWT 中间件转发到后端）：

```bash
curl -i -H 'Host: api.example.com' http://<Traefik 入口地址>:8000/admin/auth/self
```

## 配置变更

运行时配置在 `zeroweb/config/*.env`，由 `configMapGenerator` 生成 ConfigMap。修改后重新执行 `kubectl apply -k docs/k8s` 即可：生成的 ConfigMap 名称带内容哈希，Deployment 的 `envFrom` 引用随之一变，触发滚动重启。

Secret 变更不会触发重启，需要手动：

```bash
kubectl -n zeroweb rollout restart deployment/zeroweb-service-admin
```

## 镜像版本

四个业务服务统一使用 `latest` 标签（对应 GitHub Release 中的预发布镜像），`imagePullPolicy` 为 `Always`。发布新版本后执行 `kubectl -n zeroweb rollout restart deployment/zeroweb-service-<服务名>` 即可拉取最新镜像。

如需可复现部署，把镜像 tag 换成具体版本号，并将 `imagePullPolicy` 改回 `IfNotPresent`。

## 部署前需替换的示例值

- `network.yaml` 中 HTTPRoute 的 `hostnames: api.example.com`
- `network.yaml` 中 CORS 中间件的 `accessControlAllowOriginList: https://admin.example.com`
- GatewayClass 名称（若集群安装的 Traefik GatewayClass 不叫 `traefik`）

## 安全约定

- 业务服务容器以非 root（uid 1000）运行，丢弃全部 capabilities，启用 `RuntimeDefault` seccomp，且不挂载 ServiceAccount Token。
- PostgreSQL 沿用官方镜像的启动流程：以 root 启动、把 PVC 属主改为 `postgres` 后用 gosu 降权到 uid 70，因此未设置 `runAsNonRoot`；`allowPrivilegeEscalation` 为 false，其余能力保持镜像默认。
- `network-policy.yaml` 限制 PostgreSQL 只接受同命名空间内 `app.kubernetes.io/component: backend` 的 Pod 访问。该策略需要 CNI 支持 NetworkPolicy 才会生效；未安装相应 CNI 时策略会被忽略。
- 附件服务通过 `fsGroup: 1000` 获得上传目录的写权限，PVC 需为 `ReadWriteOnce` 且只运行一个副本。
