# Research: sources/cargo/src/cargo/core/resolver/encode.rs

## Purpose
This module is Cargo's lockfile codec for `Resolve`. It parses `Cargo.lock` TOML structures into a partial `Resolve` graph and serializes a `Resolve` back to the appropriate lockfile version while preserving old-format compatibility rules.

## Important APIs/Data Structures
- `into_resolve`: main decoder from `TomlLockfile` to `Resolve`.
- `build_path_deps`: reconstructs missing `SourceId`s for workspace/path packages because path dependencies omit `source` in lockfiles.
- `EncodeState<'a>`: counts package-name/version multiplicity to decide when dependency entries can omit source/version in V2+ lockfiles.
- `encodable_resolve_node`, `encodable_package_id`, `encodable_source_id`: serializer helpers for package and edge encoding.
- Lockfile schema types from `cargo_util_schemas::lockfile`: `TomlLockfile`, `TomlLockfileDependency`, `TomlLockfilePackageId`, `TomlLockfilePatch`, `TomlLockfileSourceId`.

## Control Flow
- `into_resolve` determines lockfile version support, including nightly-gated V5 handling.
- It normalizes package/root sections, reconstructs live `PackageId`s from encoded entries plus workspace path-source discovery, and collects checksums.
- It builds a lookup map by name/version/source, then walks dependency edges to build a `Graph<PackageId, _>`.
- Replacement edges, metadata-carried V1 checksums, unused patches, and a historical trailing-newline V1/V2 ambiguity are all handled before constructing `Resolve::new`.
- `build_path_deps` crawls workspace members, path dependencies, root patches, and replacements to map `(name, version)` back to path `SourceId`s.
- Serialization sorts package IDs, precomputes ambiguity counts with `EncodeState`, emits V1 metadata checksums when needed, and encodes patch entries and dependency edges in the shortest valid form for the selected `ResolveVersion`.

## Dependencies
- Resolver types: `Resolve`, `ResolveVersion`.
- Core types: `Dependency`, `GitReference`, `Package`, `PackageId`, `Patch`, `SourceId`, `Workspace`.
- Utilities: `Graph`, `InternedString`, `CargoResult`, `internal`.
- Error handling/logging: `anyhow::{Context, bail}`, `tracing::debug`.

## Integration Points
- Bridges Cargo's in-memory resolution graph with persisted `Cargo.lock`.
- Depends on workspace loading to reconstruct path packages that are intentionally under-specified in lockfiles.
- Preserves compatibility expectations used by lockfile update logic elsewhere in Cargo.

## Risks
- Lockfile compatibility rules are version-sensitive and intentionally conservative; changing encoding shortcuts can create cross-Cargo churn.
- Path dependency reconstruction is heuristic when multiple same-name path packages exist, especially in older abbreviated encodings.
- Silent skipping of missing local path packages is deliberate for removed workspace members but can hide stale lockfile entries.
- The V1/V2 trailing-newline heuristic is historical baggage and easy to break if surrounding serialization changes.

## Test/Build Signals
- The file contains many explicit `bail!`/assert paths for duplicate packages, unsupported versions, and malformed metadata encoding.
- The module comments reference lockfile compatibility tests as the expected validation mechanism, even though no local `#[cfg(test)]` block is present here.
- Serialization behavior is strongly coupled to Cargo's integration tests for lockfile preservation and upgrade behavior.
