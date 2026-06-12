# Research: sources/cargo/src/cargo/core/package.rs

## Purpose
This module defines Cargo's in-memory package representation and the package download/cache layer used after resolution. `Package` wraps a parsed `Manifest` plus its manifest path, while `PackageSet` converts resolved `PackageId`s into materialized `Package` values by consulting loaded sources and downloading crates on demand.

## Important APIs/Data Structures
- `Package`: cheap-clone wrapper around `Rc<PackageInner>` with accessors for manifest metadata, targets, dependencies, versioning, and serialization.
- `SerializedPackage`: stable export shape used for JSON-like output of package metadata.
- `PackageSet<'gctx>`: map from `PackageId` to `OnceCell<Package>`, plus a `SourceMap` and `GlobalContext`.
- `Downloads<'a, 'gctx>`: async helper that coordinates concurrent downloads, progress reporting, retries, and extraction.
- `PackageSet::download_accessible`, `filter_deps`, and `warn_no_lib_packages_and_artifact_libs_overlapping_deps`: helper routines that traverse a `Resolve` graph with compile-kind and target filtering.

## Control Flow
- `Package::new` stores a manifest and manifest path; most other `Package` methods are read-only projections of manifest state.
- `Package::serialized` constructs a reporting-friendly form by filtering out non-path metabuild targets, converting feature values to strings, and serializing dependency metadata with unstable feature context.
- `PackageSet::new` initializes an empty package cache per requested `PackageId` and validates HTTP config up front.
- `PackageSet::get_one`/`get_many` delegate to `Downloads::download`, which acquires a global cache lock and runs concurrent `get_package` futures in a `FuturesUnordered`.
- `Downloads::get_package` checks the `OnceCell` cache first, then asks the corresponding source to either return an already-ready package or describe a download. Download responses go through retry logic, progress ticks, HTTP fetch, and `source.finish_download` before insertion into the cache.
- `download_accessible` walks the resolved dependency graph, applying `CompileKind`, target activation, dev-dependency gating, and artifact dependency expansion before downloading the reachable package set.

## Dependencies
- Core types: `Manifest`, `Summary`, `Dependency`, `PackageId`, `Resolve`, `Workspace`, `Target`, `SourceId`.
- Compiler/resolver support: `CompileKind`, `RustcTargetData`, `HasDevUnits`, `ForceAllTargets`.
- Source/network layer: `SourceMap`, `MaybePackage`, HTTP client access via `GlobalContext`, retry utilities, `CacheLock`.
- Utilities: `Progress`, `HumanBytes`, `internal`, `CargoResult`.

## Integration Points
- Consumes source implementations loaded elsewhere, especially from `core/registry.rs`.
- Uses `Resolve` graph edges to decide which packages must be present before compilation.
- Serializes package state for command output and tooling integrations.
- Respects workspace and target selection rules when prefetching dependencies.

## Risks
- `OnceCell` insertion is asserted, so duplicate concurrent completion would panic if source/cache invariants break.
- Download behavior depends on correct `SourceMap` population; missing sources become internal errors.
- Artifact/dependency filtering is subtle and target-sensitive; mistakes here would cause missing downloads or spurious warnings.
- Retry/progress logic mixes network and extraction phases, so regressions can appear as hangs or misleading progress output.

## Test/Build Signals
- This file has inline assertions guarding cache insertion and graph-link expectations.
- User-visible build signals include progress messages, download summaries, warnings for dependencies missing lib targets, and contextual download errors.
- No dedicated `#[cfg(test)]` module appears here, so validation is primarily through integration behavior and debug assertions.
