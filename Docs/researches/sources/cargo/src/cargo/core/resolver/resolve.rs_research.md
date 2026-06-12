# Research: sources/cargo/src/cargo/core/resolver/resolve.rs

## Purpose

This file defines `Resolve`, Cargo's durable representation of a fully resolved package graph, and `ResolveVersion`, the lockfile serialization version selector. It is the post-search data model that the resolver produces and the rest of Cargo consumes for lockfile IO, dependency inspection, replacement mapping, feature lookup, and public-dependency queries.

## Important APIs and Data Structures

- `Resolve`: stores the dependency graph plus replacements, features, checksums, metadata, unused patches, public dependencies, lockfile version, and per-package summaries.
- `ResolveVersion`: enum of lockfile encoding versions `V1` through `V5`, with `V4` as the current default and maximum stable version in this file.
- `Resolve::new`: constructs a resolved graph and derives `reverse_replacements` plus `public_dependencies`.
- Graph inspection APIs: `path_to_top`, `contains`, `sort`, `iter`, `len`, `deps`, `deps_not_replaced`, `transitive_deps_not_replaced`, `replacement`, `replacements`.
- Metadata/lookup APIs: `features`, `features_clone`, `unused_patches`, `checksums`, `set_checksum`, `metadata`, `version`, `set_version`, `summary`, `query`, `specs_to_ids`, `extern_crate_name_and_dep_name`.
- State merge API: `merge_from`, which preserves metadata/version and validates checksum continuity against a previous lockfile.

## Control Flow

`Resolve::new` is a pure constructor. It receives the already-built graph and maps, derives `reverse_replacements`, and scans every graph edge to precompute `public_dependencies` by selecting `DepKind::Normal` edges marked `is_public()`.

`ResolveVersion::with_rust_version` implements lockfile-version selection logic based on the package's declared Rust version, mapping version ranges to lockfile formats without requiring the caller to know the defaults.

`merge_from` is the main mutating algorithm. It iterates through the previous resolve's checksums and enforces that any overlapping package either keeps the same checksum or fails with a detailed error if:

- a checksum used to be absent and is now present,
- a checksum used to be present and is now absent,
- or both are present but differ.

If checksum validation passes, it copies forward unknown lockfile metadata and preserves the previous lockfile encoding version to minimize churn.

Most read APIs are thin graph/map wrappers. Notable behavior:

- `deps` applies replacement mapping on edge targets.
- `transitive_deps_not_replaced` filters dev-only edges out for cycle checks.
- `dependencies_listed` first checks reverse replacements before falling back to the raw graph and panics if the edge is missing.
- `extern_crate_name_and_dep_name` derives the Rust extern-crate name from dependency renames and errors if the same target package is depended on under incompatible names.

`PartialEq` intentionally ignores `version`, meaning two `Resolve` values can compare equal even if they serialize using different lockfile formats.

## Dependencies

- Uses `Graph<PackageId, HashSet<Dependency>>` as the underlying graph representation.
- Depends on `Dependency`, `PackageId`, `PackageIdSpec`, `Summary`, and `Target` from Cargo core.
- Uses `InternedString` for stored feature names.
- Consumes `TomlLockfileMetadata` from `cargo_util_schemas`.
- Uses `DepKind` to derive the `public_dependencies` cache.

## Integration Points

- Produced by `resolver/mod.rs` after dependency search completes.
- Queried by `resolver/features.rs` for package summaries, dependency edges, and legacy feature lists.
- Lockfile encoding logic elsewhere depends on `ResolveVersion`, `version()`, and stable access to replacement/checksum data.
- `summary(pkg_id)` exposes the `Summary` objects that tie the resolved graph back to package metadata such as dependencies and feature maps.

## Risks

- `PartialEq` ignoring `version` is intentional but easy to misuse if a caller assumes equality implies identical lockfile serialization.
- Several APIs panic on inconsistent internal state (`is_public_dep`, `dependencies_listed`), so corrupted graph/replacement construction will fail hard rather than degrade gracefully.
- `merge_from` treats checksum divergence as a high-severity integrity error; any source replacement or alternate checksum policy must preserve these invariants.
- `deps` versus `deps_not_replaced` semantics are easy to confuse; callers must choose whether they want logical or raw graph targets.

## Test/Build Signals

- The code documents precise lockfile-version rollout windows and keeps `max_stable` separate from `default`, signaling active compatibility management across Rust releases.
- `merge_from` produces explicit corruption/replacement diagnostics, showing this type is part of Cargo's lockfile trust boundary.
- There is no local test module in this file; maintenance signals come from the detailed inline compatibility comments and invariant-enforcing panics/errors.
