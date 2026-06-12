# Research: sources/cargo/src/cargo/util/toml/mod.rs

## Purpose
This module is Cargo's main manifest loader and normalizer. It reads a `Cargo.toml` or embedded script manifest, parses TOML with span information, resolves workspace inheritance, validates package/profile/lint/dependency rules, and converts normalized TOML into either a concrete `Manifest` or `VirtualManifest`.

## Important APIs/Data Structures
- `read_manifest(path, source_id, gctx) -> CargoResult<EitherManifest)`: top-level entrypoint for disk-backed manifest loading.
- `is_embedded(path)`: classifies Rust scripts or extensionless files as embedded-manifest inputs.
- `normalize_toml(...) -> TomlManifest`: central normalization pass for package metadata, targets, dependencies, patches, and workspace state.
- `to_real_manifest(...) -> CargoResult<Manifest>`: builds a package manifest with resolved targets, dependencies, warnings, and feature gating.
- `to_virtual_manifest(...) -> CargoResult<VirtualManifest>`: builds workspace-only manifests with patch/replace handling.
- `dep_to_dependency(...)` and `to_dependency_source_id(...)`: convert TOML dependency declarations into Cargo core `Dependency` values with resolved `SourceId`.
- `InheritableFields`: cached workspace-level package/dependency/lint fields used by member manifests via `OnceCell`.
- `ManifestContext`: transient dependency-conversion context carrying `GlobalContext`, source location, active platform, and warning sink.

## Control Flow
`read_manifest` initializes warning/error buffers, reads raw text with `read_toml_string`, parses a `toml::de::DeTable` via `parse_document`, and deserializes into `manifest::TomlManifest` while tracking ignored keys in `deserialize_toml`. It then computes `Features`, derives `WorkspaceConfig`, caches workspace roots in `GlobalContext` when relevant, and runs `normalize_toml`.

After normalization, control branches by manifest kind. Package manifests flow into `to_real_manifest`, which validates edition and `rust-version` compatibility, rejects embedded-script-only forbidden fields, resolves resolver behavior, computes targets through `targets::to_targets`, checks build-target uniqueness, gathers dependencies/patches/replacements, validates profiles/lints, and returns a fully wired `Manifest`. Workspace-only manifests flow into `to_virtual_manifest`, which rejects member configuration, gathers patch/replace dependencies, validates profiles, and constructs a `VirtualManifest`.

Dependency conversion is layered. `normalize_dependencies` first rewrites inheritable workspace dependencies and path bases, then later `gather_dependencies` and `dep_to_dependency` turn normalized TOML into core dependencies, enforcing exclusivity among `git`/`path` and `registry`/`registry-index`, validating feature syntax, enabling unstable artifact dependency handling only behind `-Z bindeps`, and attaching platform/kind/public metadata.

## Dependencies
- Cargo core types: `Manifest`, `VirtualManifest`, `Dependency`, `Target`, `WorkspaceConfig`, `SourceId`, `Patch`, `ResolveBehavior`, `Edition`, `Feature`, `Features`.
- Manifest schema layer: `cargo_util_schemas::manifest::*` for TOML-shaped structs.
- Parsing/diagnostics: `toml`, `serde_ignored`, `cargo_util_terminal::report`, `crate::diagnostics::*`.
- Path and URL utilities: `cargo_util::paths`, `pathdiff`, `url::Url`.
- Misc support: `OnceCell`, `BTreeMap`, `BTreeSet`, `HashMap`, `itertools`, `anyhow`.
- Local submodules: `embedded` for script frontmatter expansion and `targets` for target normalization/discovery.

## Integration Points
- Called by Cargo code that needs manifest loading from disk or script sources.
- Shares workspace-root data with `GlobalContext::ws_roots()` so later member manifests can inherit workspace fields.
- Consumes target normalization helpers from `util::toml::targets`.
- Produces core `Manifest`/`VirtualManifest` objects used by resolution, compilation, publishing, and workspace graph construction.
- Exposes `config_patch_to_dependency` and publish-preparation helpers for configuration and packaging flows.

## Risks
- The file combines parsing, normalization, inheritance, diagnostics, and publish rewriting, so regressions can cross multiple Cargo subsystems at once.
- Embedded manifests are gated by unstable CLI state; missing or inconsistent gating would let script-only semantics leak into stable workflows.
- Dependency conversion has many mutually exclusive knobs (`git`, `path`, registry, artifact, package rename, workspace inheritance); subtle ordering bugs can misresolve sources or emit misleading diagnostics.
- Workspace inheritance is lazily loaded through `OnceCell`; errors around root discovery or cached state can surface far from the original manifest.
- Diagnostic quality depends on preserving spans and unused-key tracking; changes to parse/deserialization stages can degrade user-facing errors without breaking compilation.

## Test/Build Signals
- Heavy use of `#[tracing::instrument]` on major entrypoints indicates this code is on critical manifest-loading paths and expected to be observable in diagnostics/tracing.
- The module emits structured reports through `cargo_util_terminal::report` for TOML/frontmatter failures, showing it participates directly in end-user error presentation.
- No inline unit tests appear in this file; confidence relies on Cargo's broader testsuite and downstream callers hitting manifest parsing, workspace inheritance, patch/replace handling, and publish preparation paths.
