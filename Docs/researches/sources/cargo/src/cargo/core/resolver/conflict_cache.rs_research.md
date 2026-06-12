# Research: sources/cargo/src/cargo/core/resolver/conflict_cache.rs

## Purpose
This module caches known unsatisfiable dependency/conflict combinations so the resolver can skip retrying branches it already proved impossible. The cache is optimized for subset lookup against the currently active set of packages.

## Important APIs/Data Structures
- `ConflictStoreTrie`: trie keyed by sorted `PackageId`s, storing either a `Leaf(ConflictMap)` or nested `Node(BTreeMap<PackageId, ConflictStoreTrie>)`.
- `ConflictCache`:
  - `con_from_dep`: maps a `Dependency` to cached conflicting activation sets.
  - `dep_from_pid`: reverse index from `PackageId` to dependencies whose cached conflicts mention it.
- Query methods: `find`, `find_conflicting`, `conflicting`, `dependencies_conflicting_with`.
- Mutation method: `insert`.

## Control Flow
- `insert` stores a conflict set for a dependency in trie form and also updates the reverse index for each participating package ID.
- `ConflictStoreTrie::insert` replaces supersets/equivalent leaves with the shorter or exact conflicting set at the terminal position, which keeps subset checks effective.
- `find` walks the trie using a caller-supplied `is_active` function, optionally requiring one package to be present, and tracks the youngest activation age to prefer conflicts that enable deeper jump-back.
- `find_conflicting` adapts `find` to `ResolverContext::is_active` and debug-asserts that returned conflicts are still live.

## Dependencies
- Resolver types: `ConflictMap`, `ResolverContext`.
- Core types: `Dependency`, `PackageId`.
- Collections: `BTreeMap`, `HashMap`, `FxHashMap`, `FxHashSet`.
- Logging: `tracing::trace`.

## Integration Points
- Consumed by backtracking logic in the resolver to avoid enqueueing work known to fail.
- Uses `ResolverContext` activation ages to rank cached conflicts by how far they allow the solver to rewind.
- Reverse index supports invalidation-style reasoning around which dependencies are affected by a package activation.

## Risks
- Cache entries are never removed by design; correctness depends on the fact that each cached conflict is globally valid, not path-specific.
- The trie assumes deterministic key ordering from `ConflictMap` key iteration when inserting and checking subsets; inconsistent ordering would break subset semantics.
- Overaggressive reuse of conflicts would prune valid branches, so coupling to `ResolverContext::is_active` and `must_contain` is critical.

## Test/Build Signals
- Debug assertions verify returned conflict sets are still active and include `must_contain` when requested.
- There is no inline test module; correctness is mostly signaled by resolver backtracking quality and debug-only invariant checks.
