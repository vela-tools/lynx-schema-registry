# LYNX

**Centralized data modeling and Smart Data Model versioning.**

⚪ **Concept** · Data Pipeline cluster · Part of [Vela Tools](https://github.com/vela-tools)

---

LYNX is an idea — a concept-stage Vela Tool that hasn't started development yet. This repository exists to gather demand signals, use cases, and feedback from the community before any code is written.

If this tool would solve a problem you have, **vote and share your use case** at [velacontext.com/vela-tools](https://velacontext.com/vela-tools). Tools with the most demand get built next.

---

## The concept

Smart Data Models change. Vendors extend them, projects fork them, teams invent local variants. Without a registry, every tool that consumes models — CASSIOPEIA, the broker, validators, downstream apps — ends up with a slightly different version of the truth. Schema drift becomes invisible until something breaks in production.

LYNX would be the central registry where Smart Data Models live, version, and evolve. One source of truth that every other Vela Tool reads from.

---

## What this tool would do

- **Single registry** — All Smart Data Models in one versioned home.
- **Track drift** — See when a model diverges across projects or vendors.
- **Feed every tool** — CASSIOPEIA, the broker, validators — all read from LYNX.

---

## Who this is for

Data architects, schema owners, integration leads managing more than one project.

---

## Status

⚪ **Concept stage. No development yet.**

This repository serves as the official home for the concept — README, license placeholder, and issue tracking are live. Source code, documentation, and releases follow only after demand justifies development.

To prioritize this tool above others in the [Vela Tools roadmap](https://github.com/vela-tools), vote on the product page or share your use case.

→ **Vote and share use case:** [velacontext.com/vela-tools](https://velacontext.com/vela-tools)
→ **Email:** info@velacontext.com — subject "LYNX Use Case"

---

## Scope (planned)

If built, LYNX would integrate with the rest of the Vela suite as follows:

| For this | Use this |
|---|---|
| Schema registry and versioning | **LYNX** |
| Data ingestion and transformation | [CASSIOPEIA](https://github.com/vela-tools/cassiopeia-ngsi-ld-mapper) |
| Real-time context API | a Context Broker (protected by [LIBRA](https://github.com/vela-tools/libra-api-gateway)) |
| Semantic governance and SHACL validation | [FORNAX](https://github.com/vela-tools/fornax-semantic-governance) |
| Open data publication based on registered schemas | [PYXIS](https://github.com/vela-tools/pyxis-open-data-publisher) |

---

## Editions (planned)

When (and if) LYNX is built, it will follow the same open-core model as other Vela Tools:

| Edition | What it is | Where |
|---|---|---|
| **FOSS** | Free, self-hosted, [EUPL v1.2](LICENSE) | This repository (post-development) |
| **Pro** | Commercial license — advanced features, priority support, SLA | [velacontext.com](https://velacontext.com) |
| **Hub** | Fully managed as part of [Vela Context Data Hub](https://velacontext.com) | [velacontext.com](https://velacontext.com) |

Final feature splits between FOSS and Pro will be announced ahead of development start.

---

## Contributing

In the concept stage, the most valuable contribution is **demand signal**:

- **Vote** for this tool at [velacontext.com/vela-tools](https://velacontext.com/vela-tools)
- **Share your use case** — what would you build with LYNX?
- **Suggest improvements to the concept** — open a [feature request](../../issues/new?template=feature_request.md)

When development begins, see [CONTRIBUTING.md](CONTRIBUTING.md) for the full code contribution process. All contributions will require a Developer Certificate of Origin (DCO) sign-off (`git commit -s`).

---

## Community

- **Issues:** [GitHub Issues](../../issues) — for concept feedback and use case discussions
- **Discussions:** [GitHub Discussions](../../discussions)
- **Newsletter:** [velacontext.com/newsletter](https://velacontext.com/newsletter) — get notified when development begins
- **General contact:** info@velacontext.com
- **Security:** security@velacontext.com (see [SECURITY.md](SECURITY.md))

---

## License

When built, LYNX FOSS edition will be licensed under the **[European Union Public Licence v1.2 (EUPL-1.2)](LICENSE)** — an OSI-approved, EU-developed open-source license available in 23 EU languages.

---

## About

LYNX is part of [Vela Tools](https://github.com/vela-tools) — open-core infrastructure for the NGSI-LD ecosystem, built by [SenLab d.o.o.](https://github.com/senlab) in Ljubljana, Slovenia 🇸🇮.

Learn more at [velacontext.com](https://velacontext.com).
