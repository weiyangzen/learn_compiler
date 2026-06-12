# Research: sources/cargo/src/cargo/ops/cargo_fetch.rs

## Purpose
This module implements `cargo fetch`. It resolves the workspace, determines which dependency packages should be downloaded for the requested target platforms, optionally includes standard-library packages for `-Zbuild-std`, and forces those packages into the local package cache.

## Important APIs/Data Structures
- `FetchOptions<'a>` holds the global context and an optional list of target triples.
- `fetch(ws, options)` is the sole public entry point and returns the resolved dependency graph plus the populated `PackageSet`.
- Internal working sets include `fetched_packages`, `deps_to_fetch`, and `to_download`, which together perform a graph walk over `Resolve`.

## Control Flow
The function starts by emitting parse diagnostics and resolving the workspace with `ops::resolve_ws`. It then creates a single-job `BuildConfig` for `UserIntent::Build` so target-platform activation can be evaluated consistently with normal builds, and constructs `RustcTargetData` for the requested kinds.

It seeds traversal from workspace members. While walking dependency IDs, it records visited nodes to avoid duplicate work, pushes each visited package into `to_download`, and filters outgoing dependencies according to the requested targets. If no targets were specified, every dependency qualifies. Otherwise, a dependency is fetched only when at least one requested compile kind activates that dependency platform according to `RustcTargetData::dep_platform_activated`.

If `-Zbuild-std` is active, the function also resolves standard-library packages with `standard_lib::resolve_std` and merges them into the package set. Finally, `packages.get_many(to_download)?` forces the selected packages to be present locally, automatic GC runs, and the function returns `(resolve, packages)`.

## Dependencies
- Uses the shared resolver (`ops::resolve_ws`) and Cargo core types `Resolve`, `PackageSet`, and `Workspace`.
- Uses compiler-side target reasoning via `BuildConfig`, `RustcTargetData`, and `UserIntent`.
- Integrates with unstable standard-library resolution support through `standard_lib::resolve_std`.

## Integration Points
- `cargo fetch` is effectively a non-build specialization of the normal resolver/target-activation pipeline.
- The returned `Resolve` and `PackageSet` can be reused by callers that want fetch plus immediate follow-on work without re-resolving.

## Risks
- Target filtering is intentionally approximate; the code comments admit that not every dependency is actually compiled for every requested platform, so the fetch set is "close enough" rather than exact.
- Because it uses normal resolution first, network/index behavior and lockfile semantics are inherited from the broader resolver pipeline.
- `packages.get_many(to_download)` is the step that actually forces downloads, so any change in package-set lazy loading behavior would affect this command.

## Test/Build Signals
- The main behavioral signals are successful parse-diagnostic emission, dependency download side effects, target-filter-sensitive fetch sets, and optional build-std augmentation.
- The function is small and deterministic aside from resolver/network effects, making it a good target for integration tests that inspect which packages become cached.
- No inline tests are present in this file.
