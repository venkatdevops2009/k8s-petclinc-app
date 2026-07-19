# Kubernetes PetClinic Application

Welcome to the **k8s-petclinc-app** repository! This project demonstrates deploying a Spring Boot PetClinic application on Kubernetes.

## 📋 Overview

This repository contains configurations and scripts for deploying the PetClinic application in a Kubernetes environment. PetClinic is a Spring Boot reference application that showcases best practices for building web applications.

## 🎯 Project Goals

- Deploy PetClinic application on Kubernetes
- Manage containerized microservices
- Demonstrate Kubernetes best practices
- Enable scalable and resilient deployments

## 📁 Repository Structure

```
k8s-petclinc-app/
├── README.md
├── kubernetes/          # Kubernetes manifests
├── docker/             # Docker configuration files
├── src/                # Application source code
└── docs/               # Documentation
```

## 🚀 Quick Start

### Prerequisites

- Docker
- Kubernetes cluster (minikube, AKS, EKS, GKE, or similar)
- kubectl configured to access your cluster
- Git

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/venkatdevops2009/k8s-petclinc-app.git
   cd k8s-petclinc-app
   ```

2. **Build Docker image:**
   ```bash
   docker build -f docker/Dockerfile -t petclinc-app:latest .
   ```

3. **Deploy to Kubernetes:**
   ```bash
   kubectl apply -f kubernetes/
   ```

4. **Access the application:**
   ```bash
   kubectl port-forward svc/petclinc-app 8080:8080
   ```
   Open your browser and navigate to `http://localhost:8080`

## 📦 Features

- **Spring Boot Application** - Full-featured PetClinic web application
- **Containerized Deployment** - Docker support for easy distribution
- **Kubernetes Ready** - Production-ready Kubernetes manifests
- **Scalable Architecture** - Horizontal pod autoscaling capabilities
- **Health Checks** - Liveness and readiness probes included

## 🛠️ Technologies Used

- **Backend Framework:** Spring Boot
- **Containerization:** Docker
- **Orchestration:** Kubernetes
- **Container Registry:** Docker Hub (or your preferred registry)

## 📝 Configuration

### Environment Variables

Configure the following environment variables in your Kubernetes deployment:

```yaml
env:
  - name: SPRING_PROFILES_ACTIVE
    value: "kubernetes"
  - name: SPRING_DATASOURCE_URL
    value: "jdbc:mysql://mysql-service:3306/petclinc"
  - name: SPRING_DATASOURCE_USERNAME
    valueFrom:
      secretKeyRef:
        name: db-credentials
        key: username
```

## 🔄 Deployment Options

### Option 1: Manual Deployment
```bash
kubectl apply -f kubernetes/deployment.yaml
kubectl apply -f kubernetes/service.yaml
```

### Option 2: Using Helm
```bash
helm install petclinc ./helm/petclinc-chart
```

### Option 3: Using Kustomize
```bash
kustomize build kubernetes/overlays/production | kubectl apply -f -
```

## 📊 Monitoring

Monitor your deployment with:

```bash
# Watch pod status
kubectl get pods -w

# View logs
kubectl logs -f deployment/petclinc-app

# Check service endpoints
kubectl get svc

# Describe deployment details
kubectl describe deployment petclinc-app
```

## 🔐 Security Best Practices

- Use Kubernetes Secrets for sensitive data
- Implement Network Policies
- Enable RBAC (Role-Based Access Control)
- Keep Docker images minimal and updated
- Use resource limits and requests

## 🧪 Testing

```bash
# Run local tests
./gradlew test

# Build and test Docker image
docker build -t petclinc-app:test .
docker run -p 8080:8080 petclinc-app:test
```

## 🆘 Troubleshooting

### Pods not starting?
```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```

### Service not accessible?
```bash
kubectl get svc
kubectl port-forward svc/petclinc-app 8080:8080
```

### Image pull errors?
```bash
kubectl describe pod <pod-name>
# Check image credentials and registry access
```

## 📚 Resources

- [Spring PetClinic GitHub](https://github.com/spring-projects/spring-petclinc)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Docker Documentation](https://docs.docker.com/)
- [Spring Boot Documentation](https://spring.io/projects/spring-boot)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Author

**venkatdevops2009**

## 📞 Support

For issues, questions, or discussions, please open an issue on the [GitHub Issues page](https://github.com/venkatdevops2009/k8s-petclinc-app/issues).

---

**Happy Kubernetes Deploying!** 🎉
