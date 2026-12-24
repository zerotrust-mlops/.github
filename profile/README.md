# Zero-Trust DevSecOps & MLOps Platform

> **Enterprise-Grade, Defense-in-Depth MLOps Data Factory on Amazon EKS** — built with a strict **multi-repository GitOps architecture** separating Application Code, Modular Terraform Infrastructure, and Kubernetes Security Governance.

[![AWS EKS](https://img.shields.io/badge/Amazon%20EKS-v1.37-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/eks/)
[![Terraform](https://img.shields.io/badge/Terraform-%E2%89%A51.6.0-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Kyverno](https://img.shields.io/badge/Kyverno-v1.19.2%20Enforce-6D28D9?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kyverno.io/)
[![eBPF](https://img.shields.io/badge/VPC%20CNI-Native%20eBPF-1D4ED8?style=for-the-badge&logo=linux&logoColor=white)](https://docs.aws.amazon.com/eks/latest/userguide/cni-network-policy.html)
[![Trivy](https://img.shields.io/badge/Trivy-v0.36.0%20CI%20Gate-1904DA?style=for-the-badge&logo=aquasecurity&logoColor=white)](https://trivy.dev/)
[![Exploit Suite](https://img.shields.io/badge/Exploit%20Suite-3%2F3%20Passed-15803D?style=for-the-badge)](#empirical-security-verification)

---

## Organization Repositories

Our platform enforces separation of duties and minimal blast radius across three core repositories:

| Repository | Domain | Key Technologies & Responsibilities |
| :--- | :--- | :--- |
| **[`zerotrust-mlops/devsecops-data-factory`](https://github.com/zerotrust-mlops/devsecops-data-factory)** | **Application & CI/CD** | Financial ingestion agent (`scraper.py`), multi-stage non-root `Dockerfile` (`UID 10001`), Trivy CVE gate in GitHub Actions, Snappy Parquet persistence, IRSA `boto3` S3 upload. |
| **[`zerotrust-mlops/mlops_infrastructure`](https://github.com/zerotrust-mlops/mlops_infrastructure)** | **Cloud Infrastructure (IaC)** | Modular Terraform (`vpc`, `eks`, `ecr`, `s3`, `irsa`), Dual-AZ private subnets, EKS `v1.37`, native eBPF VPC CNI, OIDC federation, encrypted S3 data lake, private ECR. |
| **[`zerotrust-mlops/mlops_k8s_manifests`](https://github.com/zerotrust-mlops/mlops_k8s_manifests)** | **Kubernetes Governance (GitOps)** | Kyverno admission policies (`restrict-ecr-registry`, `disallow-latest-tag`), kernel-level eBPF `NetworkPolicy` isolation, Batch Job manifests, and automated penetration tests. |

---

## Platform Architecture

![AWS EKS Zero-Trust Infrastructure Architecture](https://raw.githubusercontent.com/zerotrust-mlops/devsecops-data-factory/main/docs/architecture/aws-eks-infrastructure-architecture.png)

---

## 4-Layer Zero-Trust Security Model

Every workload must satisfy four independent security boundaries before touching production data:

1. **Supply Chain & Build Hardening (`devsecops-data-factory`)**
   * Multi-stage `python:3.11-slim` build isolating `/opt/venv` from build tooling.
   * Non-root execution (`USER 10001:10001`, `/usr/sbin/nologin`).
   * GitHub Actions **Trivy `v0.36.0`** container scan failing builds on `CRITICAL` CVEs.
2. **Kubernetes Admission Governance (`mlops_k8s_manifests`)**
   * **Kyverno `v1.19.2`** (`Enforce` mode) blocks unapproved public registries (e.g., Docker Hub) and rejects mutable `:latest` or untagged images at the API boundary.
3. **Kernel-Level eBPF Micro-Segmentation (`mlops_k8s_manifests`)**
   * AWS VPC CNI native **`aws-eks-nodeagent`** enforces `default-deny-all` at the Linux `veth` interface.
   * Whitelists only CoreDNS (`53`) and HTTPS (`443`) while explicitly dropping **AWS IMDS (`169.254.169.254/32`)**, VPC (`10.0.0.0/16`), and K8s Service (`172.20.0.0/16`) CIDRs to neutralize SSRF and lateral movement.
4. **Passwordless Cloud Identity (`mlops_infrastructure`)**
   * **IRSA (IAM Roles for Service Accounts)** exchanges short-lived OIDC JWT tokens via `sts:AssumeRoleWithWebIdentity` — **zero static AWS keys** stored in secrets or code.
   * Data persisted as Snappy Parquet into an **AES-256 encrypted, versioned S3 bucket** with 4-point CIS Public Access Block.

---

## Empirical Security Verification

All security controls are continuously verified against a live EKS cluster using [`run_exploit_suite.sh`](https://github.com/zerotrust-mlops/mlops_k8s_manifests/blob/main/04-exploit-tests/run_exploit_suite.sh):

| Test | Simulated Attack | Enforcement Layer | Result |
| :--- | :--- | :--- | :---: |
| **Test 1** | Public Docker Hub image (`docker.io/library/python:3.11-slim`) | Kyverno `restrict-ecr-registry` | **PASS (Blocked)** |
| **Test 2** | Mutable `:latest` tag on private ECR image | Kyverno `disallow-latest-tag` | **PASS (Blocked)** |
| **Test 3** | AWS EC2 IMDS SSRF exfiltration (`169.254.169.254`) | eBPF `allow-pipeline-egress` | **PASS (Dropped)** |

---

## Multi-Repo GitOps Workflow

![Multi-Repository GitOps Separation & End-to-End Ingestion Workflow](https://raw.githubusercontent.com/zerotrust-mlops/devsecops-data-factory/main/docs/architecture/gitops-multi-repo-flow.png)

