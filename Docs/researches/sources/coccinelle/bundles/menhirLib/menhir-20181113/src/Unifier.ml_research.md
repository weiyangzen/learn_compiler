# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/Unifier.ml

## Purpose
This module provides a generic first-order unification engine over an arbitrary shallow signature, implemented with union-find plus an eager occurs check.

## Important APIs/Data Structures
- `module type STRUCTURE` defines the client-supplied shallow term operations `map`, `iter`, and `iter2`.
- `Make` produces abstract `variable` values backed by `descriptor UnionFind.point`.
- Each descriptor carries `id`, optional `structure`, and mutable `mark` for occurs-check traversals.
- Public exceptions are `Occurs` and `Unify`; decoded terms are `TVar` or `TNode`.

## Control Flow
`fresh` allocates a new union-find point. `unify` first checks equivalence, then merges descriptors according to four cases: variable/variable, variable/term, term/variable, and term/term. The variable/term cases perform an eager occurs check before union. In the term/term case, `S.iter2` recursively unifies children and raises `Iter2` if head constructors differ; that gets wrapped as `Unify`. `decode` then expands the solved graph into a tree, intentionally losing sharing.

## Dependencies
It depends on `UnionFind`, `Mark`, `Misc.postincrement`, and the client-provided shallow-structure operations.

## Integration Points
`SortUnification` is the direct client in this file set, but the functor is generic enough for any Menhir analysis that needs first-order unification over a custom signature.

## Risks
Decoded terms can be exponentially large if the solved graph shares heavily. Descriptor IDs are stable only until later unions occur, which matters for any external hashing keyed by `id`. Correctness also relies on the eager occurs check touching all nested structure fields.

## Test/Build Signals
Good tests cover variable-variable merging, constructor mismatches becoming `Unify`, cycle creation becoming `Occurs`, and successful decode after nested unifications. Performance-sensitive tests should also include repeated unifications with shared subterms.
