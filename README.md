# Kevin Roy Maglaqui

Backend engineer in fintech. I build payment and business systems where correctness matters: idempotent APIs, transaction safety, audit trails and multi-tenant access control. Outside my day job I build and run my own products under [Bean Enterprise Solutions](https://bean.enterprises/).

## Featured work

**[reliable-ledger](https://github.com/vinny-Kev/reliable-ledger)**: a reference payment ledger in Express 5 and PostgreSQL.
- Idempotent transfers, ordered row locking, an append-only audit log and a transactional outbox.
- Each guarantee has a test against a real database, for example 20 concurrent duplicate requests producing exactly one transfer.
- CI runs on every push, and four ADRs explain the design decisions.

**[claude-harness](https://github.com/vinny-Kev/claude-harness)**: skills, commands and hooks for Claude Code that keep agents disciplined. All five planned phases are built: architecture enforcement, request/response hardening, a `/switch` session handoff, Project Dam milestones and a QA report generator, plus a debug protocol. CI runs the validators and tests on every push.

**[Cold Friend, Come In.](https://github.com/vinny-Kev/Cold-Friend-Come-In.)**: a first-person winter survival game in Java 21 and jMonkeyEngine. It builds with warnings treated as errors and has unit tests. It's early: a procedurally generated world you can explore, with no survival gameplay yet.

**[learning-bundle](https://github.com/vinny-Kev/learning-bundle)**: earlier practice projects in Java, Rust, PHP/Laravel and TypeScript.

## Products I'm building

These are commercial, so their code is private. Each lists its real stage. Product pages are at [bean.enterprises](https://bean.enterprises/), and code is available for technical review on request.

- **Bean EMS** (in development, live pilot with sample data): a multi-tenant operations platform with inventory, expenses, tickets, connected store apps and an append-only audit log. Node.js, Express 5, PostgreSQL.
- **Clementine BOS** (pre-release): point of sale, stock and sales records for neighbourhood stores. It's an Android cashier app, a Spring Boot API with Flyway migrations, and a read-only Python owner dashboard. Kotlin, Java, Python, with CI across all three.
- **NEXUS**: a local-first command center for coding agents (discovery, tasks, shared memory, dev-server supervision). Node.js, React, Electron.

## Stack

**Daily:** Java (Spring Boot), Kotlin (Android), Node.js (Express), PostgreSQL, Python (FastAPI), TypeScript and React

**Infrastructure:** Linux, Docker, GitHub Actions

## Interests

Payment infrastructure, backend reliability, security engineering, infrastructure, developer tooling.

## Links

[Portfolio](https://kevinroymaglaqui.is-a.dev) · [LinkedIn](https://www.linkedin.com/in/kevin-roy-maglaqui-1664352b7/) · [Bean Enterprise Solutions](https://bean.enterprises/)
