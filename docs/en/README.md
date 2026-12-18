# OpenFairyGUI Documentation

This directory contains the English documentation used by the static website. It describes only the current implementation and does not preserve obsolete compatibility layers, temporary migrations, or unimplemented plans.

[中文文档](../README.md)

## Documentation index

| Document | Description |
|---|---|
| [Repository Development and Verification](./guide/development.md) | Reproducible setup, references, task routing, verification scope and PR gates. |
| [Development Task Recipes](./guide/task-recipes.md) | XML fields, UAM operations, Backend/MCP integration, publish diagnosis and protocol evidence routes. |
| [Runnable Examples and Consumer Verification](./guide/examples.md) | Reward panel states, layout animation, and card generation, SDK/MCP edit verification, isolated tarballs, real browser storage, and publish/limited recovery. |
| [Contract Sources and Operation Discovery](./guide/contracts.md) | Core/Backend-derived operations, MCP input/output schemas, binary transport and drift checks. |
| [Diagnostics and Recovery](./guide/diagnostics.md) | Diagnostic ownership, per-code guides and read-only recovery starting points; no automatic repair. |
| [Installed Documentation and Product Diagnosis](./guide/installed-docs.md) | CLI/MCP shared offline corpus, thin skill and read-only product doctor. |
| [Real Agent Task Evaluations](./guide/agent-evaluations.md) | Eleven real-tarball tasks, deterministic oracles, manual model observations and failure reproduction. |
| [Project Validation](./project-validation.md) | Shared project validation reports and API/CLI/Backend/MCP behavior. |
| [Changelog](https://github.com/OpenFairyGUI/OpenFairyGUI/blob/main/CHANGELOG.md) | Public features, fixes, breaking changes, and maintenance work by release. |
| [Roadmap](https://github.com/OpenFairyGUI/OpenFairyGUI/blob/main/ROADMAP_EN.md) | Upcoming release priorities and proposals (not a release commitment; plans live outside `docs/`). |
| [Architecture Overview](./architecture-overview.md) | Package responsibilities, UAM and backend boundaries, host adapters, and primary data flows. |
| [Editor Publish Settings](./editor-publish-settings.md) | Actual editor setting files, properties, defaults, output resolution, and current publish behavior. |
| [Publish Plugins](./publish-plugins.md) | Plugin directories, manifests, lifecycle hooks, fallback behavior, and the boundary with FairyGUI Editor plugins. |
| [Fork Codegen Policy](../fork-codegen-policy.md) | Fork-specific plugin takeover for code generation, its relationship with the upstream built-in codegen, and upstream sync impact. |
| [Fork Customization Overview](../fork-overview.md) | Inventory of this fork's features and changes, design principles, and the top-layer opaque touch-blocking warning. |
| [Publish Layout and Project Recovery](../fork-publish-and-restore.md) | Per-package bytes subfolder layout, pluginsDir, restore subfolder support and path-boundary safety, with end-to-end tutorials. |
| [ET Codegen Plugin Guide](../fork-et-codegen-guide.md) | et-fui-codegen design (overwrite/merge/preserve semantics, region markers), configuration and end-to-end tutorial. |
| [Published Project Recovery Limits](./published-project-restore-limitations.md) | Supported recovery scope, safety constraints, and information that cannot be reconstructed reliably from published artifacts. |
| [Project XML Attribute Protocol](./project-xml-attribute-reference.md) | Canonical Project XML attributes, aliases, and node-level semantics. |
| [Project XML DisplayList Tag Alignment](./project-xml-displaylist-variants.md) | Alignment among raw XML tags, protocol variants, and editor `DisplayListItem.type` values. |
| [FairyGUI Binary Package Format](./fairygui-binary-package-format.md) | V7 package blocks, component decoding, child records, and runtime-phase mapping. |
| [Fork Branch Enhancements](../CHANGELOG.md) | Distilled record of this fork's changes relative to upstream (publish path rules, CLI --plugin, code generation plugin, and more). |
| [Getting Started](./guide/getting-started.md) | Local MCP setup, installed-version checks, a first verifiable edit, and CLI / SDK entrypoints. |
| [Packages and Tools](./guide/packages.md) | Choose the right package and runtime entrypoint. |
| [Website Home](./index.md) | Entry points for guides, translated references, and the API. |

## Conventions

| Item | Policy |
|---|---|
| Audience | Agent and tool users, editor-host developers, repository maintainers, and protocol contributors. |
| Source of truth | Documentation follows the current repository implementation; synchronization requirements are defined in `AGENTS.md`. |
| Root READMEs | `README.md` and `README_EN.md` provide navigation rather than protocol specifications. |
| Website build | Use `pnpm docs:dev` for local development. `pnpm docs:build` generates the public API reference and static site. |

[Contributing](./guide/development.md#contributing)
