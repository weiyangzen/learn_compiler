# Research: sources/cargo/src/cargo/core/resolver/dep_cache.rs

## Purpose
This module is the resolver's fact cache. It lazily queries registries for candidate versions, applies replacements, caches dependency expansion for activated summaries, and computes feature/dependency requirements from a package summary plus `ResolveOpts`.

## Important APIs/Data Structures
- `RegistryQueryerAsync<'a, T: Registry>`: async query engine that talks to `Registry`, applies replacements, sorts candidates, and records used replacements.
- `RegistryQueryer<'a, T: Registry>`: poll-based wrapper with a `LocalPollAdapter` and a `summary_cache` for expanded dependency sets.
- `resolve_features`: top-level feature/dependency expansion entry point.
- `Requirements<'a>`: accumulates enabled package features and per-dependency requested features.
- `RequirementError`: distinguishes missing feature, missing dependency, and direct self-cycle cases.

## Control Flow
- `RegistryQueryerAsync::query` loads exact candidates from the registry, checks whether any candidate matches a replacement spec, resolves the replacement source if needed, rejects overlapping or version-mismatched replacements, and sorts the final summaries through `VersionPreferences`.
- `RegistryQueryer::query` exposes the async query through polling; `wait` blocks for outstanding requests and drops partially-informed summary-cache entries when not all queries finished.
- `build_deps` first reuses `summary_cache` if possible, otherwise calls `resolve_features`, queries candidate lists for each resulting dependency, attaches path context on query failures, sorts dependencies by candidate count, and caches the result together with an "all ready" bit.
- `resolve_features` filters dev dependencies, computes `Requirements`, skips unselected optional deps, and returns the final enabled feature set plus `(Dependency, FeaturesSet)` pairs.
- `build_requirements` interprets CLI or dependency-requested features, including `default` handling.
- `Requirements` recursively expands feature graph entries (`Feature`, `Dep`, `DepFeature`) and converts schema mistakes into `RequirementError`, which are later turned into either fatal root errors or resolver conflicts.

## Dependencies
- Resolver types: `ResolverContext`, `ActivateError`, `ConflictReason`, `DepInfo`, `FeaturesSet`, `ResolveOpts`, `RequestedFeatures`, `CliFeatures`, `VersionOrdering`, `VersionPreferences`.
- Core types: `Dependency`, `FeatureValue`, `PackageId`, `PackageIdSpec`, `PackageIdSpecQuery`, `Registry`, `Summary`.
- Utilities: `LocalPollAdapter`, `closest_msg`, `describe_path_in_context`, `CargoResult`, `InternedString`.

## Integration Points
- Directly feeds the resolver with candidate lists and dependency expansions.
- Cooperates with `Registry` implementations from `core/registry.rs` for source queries and replacement awareness.
- Produces feature/conflict information consumed by `resolver/context.rs` and `resolver/errors.rs`.

## Risks
- Replacement logic is strict and name/version-sensitive; incorrect specs produce early hard errors rather than soft fallback.
- `summary_cache` validity depends on full registry readiness; partial information is explicitly purged, and mistakes there would poison resolution.
- Feature expansion semantics around optional dependencies, `dep:` syntax, and CLI feature paths are subtle and easy to regress.
- Some errors become conflicts only when `parent` is present; callers must preserve that distinction to keep backtracking effective.

## Test/Build Signals
- This file relies on contextual `anyhow` errors, `closest_msg` suggestions, and structured conflict reasons for user-facing diagnostics.
- There is no local unit-test module; build/test signals come from resolver failures, cache invalidation behavior in `wait`, and debug logging around replacements and dependency queries.
