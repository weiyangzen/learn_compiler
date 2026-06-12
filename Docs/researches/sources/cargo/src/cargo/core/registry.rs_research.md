# Research: sources/cargo/src/cargo/core/registry.rs

## Purpose
This module provides Cargo's source aggregation and resolution-facing registry abstraction. `PackageRegistry` owns loaded `Source` instances, lockfile guidance, path overrides, and `[patch]` state, and it implements the `Registry` trait consumed by the resolver.

## Important APIs/Data Structures
- `Registry` trait: async query surface for dependency lookups plus source description/replacement checks.
- `PackageRegistry<'gctx>`: central source manager containing `SourceMap`, override source IDs, exact loaded-source tracking, lockfile state, yanked whitelist, patch sets, and source configuration.
- `LockedMap`: lockfile-derived map from `(SourceId, package name)` to locked package IDs plus locked dependency lists.
- `Kind`: distinguishes override, locked, and normal sources.
- Patch support: `PatchDependency<'a>`, `LockedPatchDependency`, `patches`, `patches_available`, `lock_patches`.
- Helper functions: `lock`, `summary_for_patch`, `query_overrides`, `ensure_loaded`, `load`.

## Control Flow
- `new_with_source_config` initializes empty registry state.
- `ensure_loaded` checks whether a source is already present with enough precision/lock state; otherwise it calls `load`.
- `load` materializes a `Source` from `SourceConfigMap`, inserts it, and invalidates cached metadata unless the source is already locked to an exact precise revision.
- `patch` resolves each `[patch]` dependency directly against its source, validates unused patch fields, rejects same-source and duplicate name/version cases, records patch availability, and returns patch entries that should be unlocked because the lockfile no longer matches.
- `lock_patches` rewrites stored patch summaries through `lock` so they become resolver-visible.
- `query` enforces patch locking, checks path overrides first, gathers matching patches, optionally short-circuits locked deps to a single patch, ensures the real source is loaded, and then yields locked summaries while suppressing source candidates shadowed by patches.
- `lock` rewrites summary IDs and dependencies using `LockedMap`, preserving valid `[patch]`-based locks when source IDs differ.
- `summary_for_patch` selects exactly one patch candidate or builds targeted diagnostics for zero/multi-match cases.

## Dependencies
- Core types: `Dependency`, `PackageId`, `Summary`, `Patch`, `PackageSet`, `SourceId`.
- Source layer: `Source`, `SourceMap`, `SourceConfigMap`, `IndexSummary`, `QueryKind`.
- Global utilities: `CanonicalUrl`, `GlobalContext`, `CargoResult`.
- Async/collection helpers: `FuturesUnordered`, `itertools::Itertools`.

## Integration Points
- Primary dependency metadata provider for resolver modules such as `resolver/dep_cache.rs` and `resolver/errors.rs`.
- Produces `PackageSet` via `get` after resolution completes.
- Bridges workspace/path overrides, lockfile information, and remote source queries into a single resolver-facing interface.
- Emits shell warnings for problematic path overrides and patch configuration issues.

## Risks
- Lock preservation logic is intentionally conservative and branchy; errors here can either over-constrain updates or silently unlock dependencies.
- Path overrides and `[patch]` are mutually tricky; the code explicitly rejects some combined cases and warns on dependency graph drift.
- Source identity handling depends on `SourceId` precision semantics; mistakes in `ensure_loaded`/`source_ids` can lead to stale indexes or redundant updates.
- Patch resolution ignores required features, which the code notes can degrade diagnostics into confusing "unused patch" warnings.

## Test/Build Signals
- Numerous assertions enforce patch-lock lifecycle and internal map invariants.
- User-visible signals include warnings for unused patch fields, invalid path overrides, and detailed patch mismatch errors.
- No local test module is present; this file is mainly validated through resolver behavior, lockfile workflows, and Cargo integration tests.
