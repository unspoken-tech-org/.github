<p align="center">
  <img src="https://raw.githubusercontent.com/unspoken-tech-org/.github/main/assets/readme-banner.png" alt="Unspoken Tech Org" width="800">
</p>

## About

Software engineering lab building the **Eletroluk Workshop Management System** — a live appliance repair platform operated daily by a 6-person team on local hardware, applying cloud-native engineering practices (DevSecOps CI, zero-downtime migrations, OTLP observability, automated disaster recovery, and full-stack E2E verification) without cloud lock-in.

Founded and maintained by [Vinicius Ornelas](https://github.com/OrnelasD-Rogers) — Full-Stack Engineer specializing in **Java / Spring Boot**, **PostgreSQL**, **Flutter**, and **production reliability**.

---

## Platform Architecture

```mermaid
flowchart LR
    Coord["workshop-coord<br/>Governance · Human Gates · Guardrails"]
    Front["flutter-workshop-front<br/>Flutter Desktop & Web Client"]
    API["workshop_rest_api<br/>Java 25 · Spring Boot 3.5 · PostgreSQL 16"]
    E2E["e2e-maestro<br/>70+ Maestro Flows · Fault Proxy · tmpfs DB"]
    Infra["workshop-infra (private)<br/>Terraform · Tailscale ACLs"]

    Front <-->|OpenAPI · RS256 · RFC 9457| API
    E2E -.->|Full-stack verification| Front
    E2E -.->|Full-stack verification| API
    Coord -.->|Release policy & CI checks| Front
    Coord -.->|Release policy & CI checks| API
    Coord -.->|Release policy & CI checks| E2E
    Infra -.->|Networking & IaC| API
```

---

## Repositories

| Repository | Role | Stack & Proof Points |
| :--- | :--- | :--- |
| [**`workshop_rest_api`**](https://github.com/unspoken-tech-org/workshop_rest_api) | Backend API & Observability | Java 25 LTS, Spring Boot 3.5, PostgreSQL 16, Hybrid JPA/JDBC (**2.3× lower p50**), 25+ Flyway expand/contract migrations, OTLP stack, Trivy/Spectral CI, automated pgBackRest DR restore tests |
| [**`flutter-workshop-front`**](https://github.com/unspoken-tech-org/flutter-workshop-front) | Desktop & Web Client | Flutter (Windows, Linux, Web), Dart 3.8, explicit DI composition root, `Result<T>` + RFC 9457, RS256 + OS keyring, integer-cent `Money`, **140+ test files**, automated Windows installer releases |
| [**`e2e-maestro`**](https://github.com/unspoken-tech-org/e2e-maestro) | Full-Stack E2E Harness | **70+ Maestro flows**, parallel `portless` workers, programmable fault-injection proxy (`502` / `403` / token refresh), Fake WAHA, ephemeral `tmpfs` PostgreSQL, `Semantics` selector auditor |
| [**`workshop-coord`**](https://github.com/unspoken-tech-org/workshop-coord) | Multi-Repo Governance | Release safety policy, explicit `human-gate` checkpoints, spec-driven AI-assisted delivery, wave code reviews, and automated guardrail scripts |
| **`workshop-infra`** *(private)* | Infrastructure | Terraform & Tailscale ACLs for on-premise/WAN Zero Trust networking |

---

## Product Preview

*Captured from the Flutter Web client against the isolated synthetic E2E dataset (zero real customer data).*

| Operational Dashboard | Service Order Detail & Payments |
| :---: | :---: |
| ![Operational Dashboard](https://raw.githubusercontent.com/unspoken-tech-org/flutter-workshop-front/main/docs/media/dashboard.png) | ![Service Order Detail](https://raw.githubusercontent.com/unspoken-tech-org/flutter-workshop-front/main/docs/media/service-order-detail.png) |

---

## Engineering Highlights

- **Performance & Schema Evolution:** Hybrid JPA (writes) + externalized native JDBC queries with `LATERAL JOIN` and `json_agg()` (**34 ms vs. 77 ms p50**), paired with forward-only Flyway *expand-and-contract* migrations that preserve 1-version-behind client compatibility.
- **Reliability & DevSecOps:** Every PR runs hardened CI (StepSecurity Harden Runner, Trivy, Spectral OpenAPI linting, Testcontainers 2.0), backups are continuously validated via automated pgBackRest restore workflows, and production ships full OTLP telemetry (Loki 3, Prometheus 3, Tempo, Grafana).
- **Deterministic Full-Stack Testing:** Real end-to-end journeys run across Flutter Web, the live Spring Boot API, and ephemeral `tmpfs` PostgreSQL — including live HTTP fault injection (`502`, `403`, refresh failures) and automated Flutter `Semantics(identifier:)` verification.
- **Disciplined AI-Assisted Delivery:** Architecture, product decisions, and production releases remain strictly human-owned; coding agents operate under bounded Work Items, explicit `human-gate` approvals, mandatory wave code reviews, and CI-enforced guardrails documented in [`workshop-coord`](https://github.com/unspoken-tech-org/workshop-coord).

---

## Contact

[LinkedIn](https://linkedin.com/in/vinicius-ornelas) ·
[GitHub](https://github.com/OrnelasD-Rogers) ·
ornelaz95@gmail.com
