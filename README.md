# YEKTA

**Systems · Vertical SaaS · Autonomous Engineering**

I design and ship production software end-to-end — from declarative NixOS infrastructure and multi-tenant TypeScript products to multi-agent engineering pipelines with independent QA gates.

[![TypeScript](https://img.shields.io/badge/TypeScript-0D1117?style=flat-square&logo=typescript&logoColor=3178C6)](#)
[![Next.js](https://img.shields.io/badge/Next.js-0D1117?style=flat-square&logo=nextdotjs&logoColor=FFFFFF)](#)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0D1117?style=flat-square&logo=postgresql&logoColor=4169E1)](#)
[![NixOS](https://img.shields.io/badge/NixOS-0D1117?style=flat-square&logo=nixos&logoColor=5277C3)](#)
[![Python](https://img.shields.io/badge/Python-0D1117?style=flat-square&logo=python&logoColor=3776AB)](#)
[![Docker](https://img.shields.io/badge/Docker-0D1117?style=flat-square&logo=docker&logoColor=2496ED)](#)

---

### Selected Work

| Project | Focus | Stack |
| :--- | :--- | :--- |
| **[rOndevu](https://github.com/yekta100110/rondevu)** | Vertical SaaS scheduling & calendar engine for local businesses ([rondevu.org](https://rondevu.org)) | Next.js, tRPC, Prisma, PostgreSQL, Turborepo |
| **[agentic-engineering-os](https://github.com/yekta100110/agentic-engineering-os)** | Sanitized blueprint for SSOT-driven multi-agent software delivery & QA release gates | Markdown SSOT, Skill Routing, QA Gates |
| **[nixos-blueprint](https://github.com/yekta100110/nixos-blueprint)** | Declarative NixOS + Home Manager architecture for reproducible workstations & self-hosted services | Nix Flakes, Home Manager, Docker |

---

### Engineering Architecture

```mermaid
flowchart LR
  subgraph Infra["Declarative Infrastructure"]
    N["NixOS Flakes & Home Manager"] --> D["Self-Hosted Containers"]
  end
  subgraph Delivery["Autonomous Engineering"]
    S["SSOT Memory & Skills"] --> A["Role-Scoped Agents"] --> Q["Independent QA Gate"]
  end
  subgraph Product["Production SaaS"]
    R["rOndevu · Next.js / tRPC / Prisma / Postgres"]
  end
  Infra --> Product
  Delivery --> Product
```

---

### Core Stack

- **Application:** TypeScript, Next.js (App Router), React, Tailwind CSS, tRPC, Prisma, PostgreSQL, Turborepo
- **Messaging & Automation:** Webhooks, WhatsApp/SMS pipelines, multi-provider OTP, n8n
- **Infrastructure:** NixOS, Linux, Docker, Self-hosted PaaS, GitHub Actions
- **Tooling:** Python, Node.js, Bash
