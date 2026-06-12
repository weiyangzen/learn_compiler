# Research: sources/cargo/src/cargo/core/resolver/context.rs

## Purpose
This module defines the mutable-yet-cheaply-cloneable state snapshot carried through Cargo's dependency resolution backtracking. It records activated packages, enabled features, native-library `links` claims, and parent edges for diagnostics and graph reconstruction.

## Important APIs/Data Structures
- `ResolverContext`: holds `age`, `activations`, `resolve_features`, `links`, and `parents`.
- `ContextAge = usize`: monotonic decision counter used to guide backtracking.
- `Activations`: `im_rc::HashMap<ActivationsKey, (Summary, ContextAge)>` keyed by semver/source compatibility class.
- `parents`: `Graph<PackageId, im_rc::HashSet<Dependency, ...>>` recording why a package was activated.

## Control Flow
- `new` creates empty persistent maps/graph structures.
- `flag_activated` inserts a summary into `activations`, enforces single-`links` ownership, records patched-source alias activations when a dependency source differs from the chosen summary source, and checks whether the requested features are already satisfied.
- Feature reuse checks distinguish `RequestedFeatures::CliFeatures` from dependency-driven feature requests because root CLI feature syntax is not directly comparable to stored dependency feature sets.
- `is_active` returns the age for an exact currently activated package ID.
- `is_conflicting` checks that a parent and every package in a `ConflictMap` remain active, returning the newest activation age among them.
- `resolve_replacements` asks the registry query cache which activated packages were satisfied via replacements.
- `graph` converts persistent internal parent structures into a standard `Graph<PackageId, HashSet<Dependency>>`.

## Dependencies
- Resolver support: `RequestedFeatures`, `RegistryQueryer`, `ActivateResult`, `ResolveOpts`, `ConflictMap`, `ConflictReason`, `FeaturesSet`, `ActivationsKey`.
- Core types: `Dependency`, `PackageId`, `Summary`, `Registry`.
- Utility support: `Graph`, `InternedString`, `INTERNED_DEFAULT`.

## Integration Points
- Central shared state for resolver search, backtracking, conflict analysis, and diagnostics.
- Supplies parent-path information used by `resolver/errors.rs`.
- Feeds replacement mapping and graph extraction into later lockfile and reporting stages.

## Risks
- The alias-activation logic for `[patch]` sources is subtle but necessary to prevent semver-compatible duplicates from appearing across patched and unpatched source IDs.
- `links` collisions are converted into activation errors early; missing that check would defer failure until link time.
- Persistent data structures make cloning cheap, but callers still need to manage `age` correctly for backtracking heuristics to remain sound.

## Test/Build Signals
- Debug assertions verify semver-compatibility assumptions and graph-link uniqueness.
- No inline test module appears here; validation is through resolver correctness, conflict handling, and diagnostics that depend on parent graphs.
