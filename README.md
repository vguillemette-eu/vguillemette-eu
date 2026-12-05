# Hey, I'm Vincent 👋

**Software Architect turned DevSecOps & Sovereign AI Tinkerer.**

After years of designing and building software systems, I fell down te infrastructure, Kubernetes, and security rabbit hole-and never really came back. This GitHub is my public engineering workbench: a place where I build, break, automate, and document everything from bare-metal Proxmox provisioning to self-hosted RAG pipelines.

> *"Build to learn, break to understand, document so future-me doesn't panic at 2 AM."*

<!--
---

## 🗺️ How Everything Fits Together

I like keeping things modular: **reusable infrastructure bricks** spin up **disposable labs** and **declarative GitOps platforms**, which then run apps, security sensors, and AI workloads.

```mermaid
flowchart TD
    subgraph Infra["🏗️ 02 · Reusable IaC & Automation"]
        TF["tf-proxmox-*<br/>(OpenTofu Modules)"]
        ANS["ansible-*<br/>(Hardening & kubeadm)"]
        TF -->|Generates dynamic inventory| ANS
    end

    subgraph Runtime["☸️ 03 & 04 · Kubernetes & Sandboxes"]
        LAB["lab-*<br/>(Ephemeral CKA/CKS Arenas)"]
        PLAT["k8s-*<br/>(GitOps, Cilium, Observability)"]
    end

    subgraph Workloads["🚀 05, 06 & 07 · Security, Apps & AI"]
        SEC["sec-*<br/>(Supply Chain, Wazuh, Kyverno)"]
        APP["app-*<br/>(.NET & Go Cloud-Native)"]
        AI["ai-*<br/>(Sovereign RAG & SecOps Agents)"]
    end

    ANS -->|Provisions clusters| LAB
    ANS -->|Bootstraps platform| PLAT
    PLAT --> SEC
    PLAT --> APP
    PLAT --> AI
```

## 🏷️ Naming Convention (So Nothing Gets Lost)

Every repo follows a simple prefix system so you know what's inside before even clicking:

| Prefix | What's inside | Favorite Tools |
|---|---|---|
| `tf-*` | Infrastructure as Code | OpenTofu, Terraform, Proxmox, Cloud-Init, WireGuard |
| `ansible-*` | Config Management & Hardening | Ansible, Linux Hardening, `containerd`, `kubeadm` |
| `k8s-*` | Kubernetes Platform & GitOps | FluxCD / ArgoCD, Cilium, Gateway API, Prometheus, Loki, SOPS |
| `lab-*` | Disposable Training Sandboxes | Taskfile, Automated Break/Fix Scenarios (CKA / CKS) |
| `sec-*` | Security & DevSecOps | Trivy, Syft, Cosign, Kyverno, Wazuh, Falco |
| `app-*` | Cloud-Native Applications | .NET / C#, Go, OpenTelemetry, Distroless Containers |
| `ai-*` | Sovereign AI & RAG Systems | Qdrant, Ollama / vLLM, Envoy AI Gateway, Eval Harnesses |
| `ops-*` | Runbooks, Notes & CLI Tooling | Markdown Runbooks, Post-Mortems, Bash/Go Helpers |

## 📚 The Workbench Catalog

### 🧠 01 · Field Notes & Runbooks

- **ops-engineering-runbooks** — Step-by-step survival guides for `kubeadm` upgrades, `etcd` restores, and certificate rotations.
- **ops-postmortems-archive** — Honest, blameless root-cause analyses from things I broke in my homelab.
- **ops-cka-cks-field-notes** — High-density CLI cheat sheets (`kubectl`, `etcdctl`, `crictl`, `openssl`, and fast debugging trees).

### 🏗️ 02 · Reusable Infrastructure & Automation

- **tf-proxmox-vm-module** `🚧 In Progress` — Opinionated OpenTofu module to spin up Proxmox cloud-init nodes and auto-generate an Ansible inventory.
- **ansible-k8s-kubeadm-cluster** `🚧 In Progress` — Idempotent Ansible roles for OS prep, containerd, multi-node kubeadm bootstrap, and rolling upgrades.
- **ansible-role-linux-hardening** `🗓️ Planned` — Baseline SSH, `sysctl`, firewall, and `auditd` hardening inspired by CIS benchmarks.
- **tf-ovh-scaleway-hybrid** `🗓️ Planned` — European cloud edge nodes linked back to on-prem hardware over WireGuard.

### ☸️ 03 · Kubernetes Platform & GitOps

- **k8s-gitops-bootstrap** `🗓️ Planned` — Declarative cluster layout cleanly separating core platform add-ons from environment overlays.
- **k8s-cilium-gateway-mesh** `🗓️ Planned` — eBPF networking with Cilium, default-deny NetworkPolicies, Gateway API routing, and Hubble flows.
- **k8s-observability-stack** `🗓️ Planned` — Metrics, logs, and traces all in one place (Prometheus, Loki, Tempo, OpenTelemetry).
- **k8s-secrets-management** `🗓️ Planned` — Keeping secrets out of Git plaintext using SOPS, `age`, and External Secrets Operator.

### 🧪 04 · Disposable Training Arenas

- **lab-cka-troubleshooting-arena** `🚧 In Progress` — Ephemeral multi-node cluster orchestrated via `Taskfile` (OpenTofu + Ansible) with automated break/fix scenarios for CKA prep.
- **lab-cks-runtime-hardening** `🗓️ Planned` — Sandbox for experimenting with Falco runtime alerts, Seccomp/AppArmor profiles, and admission policies.

### 🛡️ 05 · Security & DevSecOps

- **sec-cicd-supply-chain-templates** `🗓️ Planned` — Reusable GitHub Actions pipelines with Trivy vulnerability gates, Syft SBOMs, and Cosign image signing.
- **sec-kyverno-policy-library** `🗓️ Planned` — Guardrails for Kubernetes clusters (non-root pods, read-only filesystems, signed images only).
- **sec-wazuh-siem-homelab** `🗓️ Planned` — Host and container security monitoring with custom detection rules.

### 💻 06 · Cloud-Native Applications

- **app-dotnet-clean-microservice** `🗓️ Planned` — .NET / C# Minimal API wired with OpenTelemetry, packed in a distroless image, and scaled with KEDA.
- **app-go-k8s-health-operator** `🗓️ Planned` — Small Kubernetes custom controller written in Go to practice reconciliation loops and CRDs.

### 🤖 07 · Sovereign AI & RAG Engineering

- **ai-sovereign-rag-pipeline** `🗓️ Planned` — Self-hosted RAG stack (Qdrant, embedding workers, Ollama/vLLM inference) running on Kubernetes.
- **ai-secops-log-triage-agent** `🗓️ Planned` — Agentic workflow querying Loki and Wazuh logs to summarize incidents and suggest fixes.
- **ai-rag-eval-benchmark** `🗓️ Planned` — Automated benchmark harness tracking retrieval recall, faithfulness, and token latency.

## 🧭 A Few Guiding Principles

- **Reproducible over manual:** If I have to run a command twice, it belongs in OpenTofu, Ansible, or a `Taskfile`.
- **Security isn't an afterthought:** Default-deny networks, least-privilege RBAC, non-root containers, and zero hardcoded secrets—even in a lab.
- **Open & Sovereign:** Strong preference for open-source standards and European cloud providers (Proxmox on-prem, OVHcloud, Scaleway) with zero vendor lock-in.
- **Pragmatic > Dogmatic:** Use the simplest tool that solves the problem cleanly.
-->

<!--
**vguillemette-eu/vguillemette-eu** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
