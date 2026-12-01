# Unimatrix — Public Documentation

**Unimatrix is persistent memory infrastructure for AI** — a shared, durable memory layer that
Claude, ChatGPT, Gemini, Cursor, Windsurf, and custom agents read from and write to over the
Model Context Protocol (MCP).

- **Cross-LLM continuity** — start with one AI, continue with another. Same context, always.
- **Cross-device sync** — iPhone, iPad, desktop, self-hosted server. The conversation never breaks.
- **Encrypted & auditable** — AES-256-GCM at rest, TLS 1.3 in transit, explicit memory tool access,
  audit logging, and Postgres row-level security.
- **Self-hostable** — the full stack ships as Docker images for teams that need full data control.

> **The Unimatrix source code and build are proprietary and closed-source.** The live product,
> documentation, and downloads live at **https://deployunimatrix.com**. This repository contains
> only public-facing documentation and media assets; it is not a mirror of the product source.

## Quick links

| Resource | URL |
|---|---|
| Product | https://deployunimatrix.com |
| MCP configuration guide | [`docs/mcp-configuration.md`](docs/mcp-configuration.md) |
| Live API documentation | https://deployunimatrix.com/docs/api |
| MCP reference | https://deployunimatrix.com/docs/mcp |
| Quickstart | https://deployunimatrix.com/quickstart |
| Prompt library (free, no signup) | https://deployunimatrix.com/prompts |
| Help center | https://deployunimatrix.com/help |
| Press & media kit | https://deployunimatrix.com/press |
| Media boilerplate & facts | [`docs/media-kit.md`](docs/media-kit.md) |
| Recommended stack (affiliate-ready) | [`docs/recommended-stack.md`](docs/recommended-stack.md) |

## Contributing docs

Open a pull request against this repository. The documentation in this repo mirrors the public
pages on deployunimatrix.com; factual updates must match what the live product actually does.

## License

The documents and assets in this repository are licensed under the
[Creative Commons Attribution 4.0 International](LICENSE) license (CC BY 4.0). The Unimatrix
name, logos, and marks remain property of Cimbro LLC and may only be used per the media kit terms.

## Contact

Press and interview requests: **hello@deployunimatrix.com**

## Agent skills and marketplace installation

Install the companion skills and find client setup, listing status, and pricing boundaries in [the marketplace guide](docs/marketplaces.md).

```text
/plugin install unimatrix --marketplace tjpoisal/unimatrix-docs
```
