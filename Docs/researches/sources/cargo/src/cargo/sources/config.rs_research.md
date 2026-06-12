# Research: sources/cargo/src/cargo/sources/config.rs

## Purpose
`config.rs` parses Cargo `[source]` configuration into a runtime mapping that can instantiate concrete sources, follow `replace-with` chains, and optionally overlay local sources on top of remote ones. It is the main implementation behind Cargo source replacement.

## Important APIs/data structures
- `SourceConfigMap<'gctx>` is the central structure. It stores parsed source definitions (`cfgs`), a reverse map from `SourceId` to source name (`id2name`), optional overlay mappings, and the associated `GlobalContext`.
- `SourceConfigDef` is the TOML-deserializable shape of `[source.<name>]`, supporting `replace-with`, `directory`, `registry`, `local-registry`, `git`, `branch`, `tag`, and `rev`.
- `SourceConfig` is the normalized internal representation containing the resolved `SourceId` and optional replacement target plus configuration origin string.
- Public constructors:
  - `new` loads built-ins plus user config.
  - `new_with_overlays` extends `new` with explicit overlay pairs.
  - `empty` provides only built-in defaults like crates.io.
- `load(id, yanked_whitelist)` resolves a `SourceId` through replacement chains and returns a boxed `Source`.

## Control flow
Construction starts with `empty`, which seeds crates.io and sparse/http variants, plus a test-only alternate URL override. `new` then loads `source` configuration from `GlobalContext` and feeds each entry through `add_config`.

`add_config` validates that exactly one location kind is specified, resolves relative paths, builds a concrete `SourceId`, enforces that `branch`/`tag`/`rev` only accompany `git`, and stores the normalized definition through `add`. `add` also rejects duplicate `SourceId` definitions except for the built-in crates.io slot, which users may redefine.

At use time, `load` checks whether the requested `SourceId` has a configured name. If not, it delegates to `load_overlaid`, which loads the source directly and optionally wraps it in `DependencyConfusionThreatOverlaySource`. If the source is configured, `load` follows `replace-with` pointers until it reaches a terminal source or alternate registry name. It detects self-cycles, preserves `precise` information when mapping to the new source, remaps yanked-whitelist package IDs to the replacement source, and enforces two safety checks: replacements may not drop checksum support when the original source had it, and sources requiring a precise lockfile cannot be replaced when the original `SourceId` lacks a precise revision.

## Dependencies
- Core identifiers: `SourceId`, `PackageId`, `GitReference`.
- Source implementations: dynamic `Source`, `ReplacedSource`, and `DependencyConfusionThreatOverlaySource`.
- Configuration utilities: `GlobalContext`, `ConfigRelativePath`, `OptValue`, `IntoUrl`.
- URL parsing and diagnostics: `url::Url`, `anyhow`, `tracing`.

## Integration points
- `SourceConfigMap` is used by vendoring and general dependency resolution to honor `[source]` replacement rules.
- `SourceId::load` remains the low-level source factory; this module wraps it with replacement and overlay semantics.
- Overlay support integrates with private dependency-confusion mitigation flows by impersonating a remote source with locally overlaid packages.

## Risks
- Replacement chains are name-driven, so missing names or cycles turn into configuration-time failures.
- Replacing checksum-capable sources with checksum-less ones is prohibited because lockfile semantics would become unsound.
- `requires_precise` enforcement means vendored or git-like replacements can fail unless a lockfile already fixed the source revision.
- Only one source location per `[source.<name>]` is accepted; misconfigured hybrid definitions error out immediately.

## Test/build signals
There are no local unit tests in this file. Reliability signals come from extensive validation paths, precise configuration-origin reporting in errors, and direct coupling to `SourceId` constructors and `ReplacedSource`, which are foundational Cargo mechanisms exercised broadly in integration tests.
