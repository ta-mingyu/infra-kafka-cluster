# 🐳 Local Kubernetes Kafka Cluster Guide

이 가이드는 Docker Desktop의 Kubernetes 환경에서 로컬 Kafka 클러스터를 배포하고 테스트하는 방법을 안내합니다.

## 📋 사전 요구 사항 (Prerequisites)

*   **Docker Desktop**: Kubernetes가 활성화되어 있어야 합니다.
*   **Helm**: Helm CLI가 설치되어 있어야 합니다.
*   **Kubectl**: Kubernetes 제어 도구가 설치되어 있어야 합니다.

---

## 🚀 배포 단계 (Deployment Steps)

### 1. Docker 이미지 빌드 (Build Docker Image)

이 Helm chart는 사용자 정의 Kafka 이미지를 사용하도록 설정되어 있습니다 (`kafka-custom:latest`). 따라서 먼저 이미지를 빌드해야 합니다.

`Dockerfile`이 있는 디렉토리(예: `infra/docker/kafka-cluster`)로 이동하여 아래 명령어를 실행하세요.

```bash
# Dockerfile이 있는 위치에서 실행
docker build -t kafka-custom:latest .
```

> **참고**: Docker Desktop을 사용하는 경우, 로컬에서 빌드한 이미지는 Kubernetes에서 바로 사용할 수 있습니다 (`imagePullPolicy: IfNotPresent` 설정 덕분). 별도의 레지스트리에 푸시할 필요가 없습니다.

### 2. Helm Chart 설치 (Install Helm Chart)

`infra/helm/kafka-cluster` 디렉토리(이 파일이 있는 위치)에서 아래 명령어를 실행하여 차트를 배포합니다.

```bash
# 차트 의존성 업데이트 (필요한 경우)
# helm dependency update ./charts/kafka-cluster

# 차트 설치 (release 이름을 'my-kafka'로 지정)
helm install my-kafka ./charts/kafka-cluster

# 특정 Namespace에 설치 (예: 'kafka' namespace)
# Namespace가 존재하지 않으면 생성 후 설치
helm install my-kafka ./charts/kafka-cluster -n kafka --create-namespace
```

### 3. Namespace 설정 (Optional)

`values.yaml`에서 `namespaceOverride`를 설정하여 차트 수준에서 Namespace를 고정할 수도 있습니다.

```yaml
# values.yaml
namespaceOverride: "kafka"
```

### 4. 상태 확인 (Verify Status)

Pod들이 정상적으로 생성되고 있는지 확인합니다.

```bash
kubectl get pods -w
```

3개의 Kafka 브로커(`kafka-cluster-0`, `1`, `2`)와 1개의 Kafka UI(`...-ui-...`) Pod가 `Running` 상태가 될 때까지 기다립니다.

### 5. Kafka UI 접속 (Access Kafka UI)

Kafka UI에 접속하여 클러스터 상태를 시각적으로 확인해 봅니다. 로컬에서 접속하기 위해 포트 포워딩을 사용합니다.

```bash
# Kafka UI 서비스 포트 포워딩 (8080 포트 사용)
kubectl port-forward -n kafka svc/my-kafka-kafka-cluster-ui 8080:8080
```

브라우저에서 [http://localhost:8080](http://localhost:8080) 으로 접속하세요.
'local-cluster'가 등록되어 있고 브로커들이 온라인 상태인지 확인합니다.

---

## 🛠️ 문제 해결 (Troubleshooting)

### Pod가 `ImagePullBackOff` 또는 `ErrImagePull` 상태인 경우
*   **원인**: `kafka-custom:latest` 이미지를 찾을 수 없습니다.
*   **해결**: 1단계로 돌아가 이미지를 정상적으로 빌드했는지 확인하세요. `docker images | grep kafka-custom` 명령어로 확인할 수 있습니다.

### Pod가 `Pending` 상태에서 멈춘 경우
*   **원인**: PVC(Persistent Volume Claim)를 할당받지 못했을 수 있습니다.
*   **해결**: `kubectl get pvc`를 확인하세요. Docker Desktop은 기본적으로 호스트 경로를 사용하는 StorageClass를 제공하지만, 만약 `Bound` 상태가 아니라면 스토리지 설정을 확인해야 합니다.

### 외부(Host)에서 브로커에 직접 접속하고 싶은 경우
현재 설정은 클러스터 내부 통신(`kafka-ui` 등)에 최적화되어 있습니다. 호스트 머신에서 직접 `9092` 포트로 브로커에 붙으려면 `kubectl port-forward`를 사용해야 하지만, 클라이언트 설정(Advertised Listeners) 문제로 연결이 원활하지 않을 수 있습니다. **Kafka UI를 통한 관리를 권장합니다.**
