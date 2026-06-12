# Research: sources/cargo/src/cargo/core/resolver/mod.rs

## Purpose

This file is the top-level implementation of Cargo's dependency graph resolver. It coordinates candidate discovery, activation, conflict tracking, and backtracking to produce a `Resolve` graph from root package summaries, dependency constraints, and version preferences. It is the main NP-hard search engine for selecting package versions and coarse feature usage.

## Important APIs and Data Structures

- `resolve(...) -> CargoResult<Resolve>`: public entry point for full graph resolution.
- `activate_deps_loop`: iterative DFS/backtracking engine that resolves all remaining dependencies.
- `activate`: activates a chosen `Summary`, queries/builds its dependency list, and returns a `DepsFrame`.
- `BacktrackFrame`: snapshot of resolver state used to restart search at an older decision point.
- `RemainingCandidates`: filtered candidate iterator that enforces semver and `links` constraints before activation.
- Conflict-related types are imported from `types.rs`: `ConflictMap`, `ConflictReason`, `DepsFrame`, `RemainingDeps`, `ResolverProgress`, `FeaturesSet`, and `RcVecIter`.

## Control Flow

`resolve` constructs a `RegistryQueryer`, initializes a global conflict cache, and repeatedly runs `activate_deps_loop` until registry async/network work is complete. It then materializes a `Resolve` object from the finished `ResolverContext`, computes checksums, replacements, features, and summaries, and runs final validation via `check_cycles` and `check_duplicate_pkgs_in_lockfile`.

`activate_deps_loop` seeds the search by activating all root summaries. It then enters an iterative loop over `RemainingDeps::pop_most_constrained`, which always chooses the next dependency frame with the fewest candidate versions. For each dependency edge:

- it constructs `RemainingCandidates`,
- accumulates local `conflicting_activations`,
- tries candidates one by one,
- optionally saves `BacktrackFrame`s when alternatives remain,
- calls `activate` to extend the current context,
- prunes work if cached conflicts prove a subtree is doomed,
- or backtracks with `find_candidate` if no candidate works.

`activate` updates parent edges in the resolver context, checks whether the package is already activated or replaced, queries dependency/build information through `RegistryQueryer::build_deps`, records used features into `resolve_features`, and returns a `DepsFrame` containing the candidate's remaining dependencies.

`RemainingCandidates::next` performs cheap pre-activation filtering. It rejects summaries that would violate Cargo's one-semver-compatible-version rule or duplicate a `links` key, storing the corresponding `ConflictReason` for error reporting and future backjumping.

`generalize_conflicting` tries to derive an older, broader conflict from a local failure by rewriting dependency-specific conflicts into parent-package conflicts and caching the generalized result.

`find_candidate` scans the backtrack stack for the youngest decision point whose removal could actually change the failed outcome. This is the backjumping optimization that avoids naive one-frame-at-a-time backtracking when the conflict set proves newer frames are irrelevant.

Final validators:

- `check_cycles` walks the finished `Resolve` graph and errors with a reconstructed dependency path if a cycle exists.
- `check_duplicate_pkgs_in_lockfile` ensures lossy lockfile encoding cannot collapse distinct packages into the same serialized identity.

## Dependencies

- Depends on `Summary`, `Dependency`, `PackageId`, `PackageIdSpec`, and `Registry` from Cargo core.
- Uses `Resolve` and `ResolveVersion` from `resolver/resolve.rs` to construct the final graph artifact.
- Uses behavior and queue/conflict types from `resolver/types.rs`.
- Uses `VersionPreferences` and `VersionOrdering` from `resolver/version_prefs.rs` to influence candidate ordering.
- Uses `RequestedFeatures` from `resolver/features.rs` for dependency-activated feature requests.
- Delegates registry querying and dependency construction to sibling modules `context`, `dep_cache`, `conflict_cache`, and `errors`.

## Integration Points

- Root summaries arrive with `ResolveOpts`, so this file is where feature requests and dev-dependency policy first influence graph expansion.
- The `resolve_features` map populated here becomes legacy feature data stored in `Resolve`, later cross-checked by `resolver/features.rs`.
- `Resolve::new` is the handoff boundary between search-time `ResolverContext` state and the stable resolved graph API used by the rest of Cargo.
- Lockfile encoding and validation depend on `ResolveVersion` and `encode::encodable_package_id`, making this file responsible for catching serialization ambiguities early.

## Risks

- The search is explicitly heuristic and backtracking-heavy; small changes to candidate ordering, conflict generalization, or queue ordering can have outsized performance effects.
- Correctness of backjumping depends on `ConflictMap` completeness. The code explicitly notes abnormal situations where conflict data may be incomplete after backtracking.
- `[replace]` handling is special-cased and acknowledged as fragile in comments.
- The main loop stores cloned snapshots in `BacktrackFrame`; disabling current optimizations could cause significant allocation and runtime regression on large graphs.
- Final lockfile collision checking exists because serialized `PackageId` encoding is lossy for some sources, especially paths; removing it would permit corrupt lockfiles.

## Test/Build Signals

- `ResolverProgress` is integrated into the hot loop to emit tty-only status and debug assertions on maximum tick/runtime, signaling that this path is performance-critical and guarded by Cargo's own tests.
- The file contains extensive internal comments documenting invariants for conflict caching, backtracking, and pruning, which serve as maintenance constraints.
- Multiple fatal `bail!`/error-construction paths show this file is also responsible for user-facing diagnostics when no valid resolution exists.
