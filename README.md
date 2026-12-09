# k8s-work-lab

A small Kubernetes lab that runs a Node.js web app backed by MongoDB. It is meant for local practice with minikube and `kubectl`.

## Architecture

```
            (port-forward / NodePort 30100)
Browser ──► webapp-service (NodePort 3000)
                  │
                  ▼
            webapp-deployment  (nanajanashia/k8s-demo-app:v1.0, port 3000)
                  │  DB_URL=mongo-service, user/password from secret
                  ▼
            mongo-service (ClusterIP, port 27017)
                  │
                  ▼
            mongo-deployment   (mongo:5.0, port 27017)
```

## Files

| File | Kind | Purpose |
|------|------|---------|
| `mongo-secret.yaml` | Secret | MongoDB root username and password (`mongo-user`, `mongo-password`), base64-encoded. |
| `mongo-config.yaml` | ConfigMap | `mongo-url`: the host name the webapp uses to reach MongoDB (`mongo-service`). |
| `mongo.yaml` | Deployment + Service | Runs MongoDB 5.0 with the root credentials from the secret, and exposes it inside the cluster as `mongo-service` on port 27017. |
| `webapp.yaml` | Deployment + Service | Runs the demo web app on port 3000, reads `USER_NAME`, `USER_PWD` and `DB_URL` from the secret and config map, and exposes it as `webapp-service` (NodePort `30100`). |

## Prerequisites

- [minikube](https://minikube.sigs.k8s.io/docs/start/) with a running cluster (`minikube start`)
- [kubectl](https://kubernetes.io/docs/tasks/tools/) configured to use the minikube context

## Setup

1. **Create the secret.** The file `mongo-secret.yaml` holds base64-encoded values, so either apply it as-is or create the secret yourself without committing credentials:

   ```bash
   kubectl create secret generic mongo-secret \
     --from-literal=mongo-user=<username> \
     --from-literal=mongo-password=<password>
   ```

2. **Apply the config and the database.**

   ```bash
   kubectl apply -f mongo-config.yaml
   kubectl apply -f mongo.yaml
   ```

3. **Deploy the web app.**

   ```bash
   kubectl apply -f webapp.yaml
   ```

4. **Check that everything is running.**

   ```bash
   kubectl get pods
   kubectl get svc
   ```

## Accessing the web app

Option 1, port-forward (works from Windows and other hosts that can't route to the minikube network):

```bash
kubectl port-forward svc/webapp-service 3000:3000
```

Then open <http://localhost:3000>.

Option 2, NodePort (node port `30100`):

```bash
minikube service webapp-service --url
```

or directly at `http://$(minikube ip):30100`.

## Troubleshooting

- **Blank page or connection refused:** the webapp is probably crash-looping. Check its status and the logs from the previous crash:

  ```bash
  kubectl get pods
  kubectl logs <webapp-pod-name> --previous
  ```

- **`MongoTimeoutError` / `ECONNREFUSED ...:27017`:** the webapp cannot reach MongoDB. Confirm that `mongo-service` exposes port **27017** (`kubectl get svc mongo-service`). The app connects to MongoDB's default port, so the service port must match it.
- **Secret or config not found:** make sure `mongo-secret` and `mongo-config` exist before applying `webapp.yaml`, or the pod will fail to start.
- **Restart after a config change:** `kubectl rollout restart deployment webapp-deployment`.

## Cleanup

```bash
kubectl delete -f webapp.yaml
kubectl delete -f mongo.yaml
kubectl delete -f mongo-config.yaml
kubectl delete secret mongo-secret
```
