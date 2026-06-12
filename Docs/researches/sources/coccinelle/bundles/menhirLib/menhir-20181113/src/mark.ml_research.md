# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/mark.ml

## Purpose
`mark.ml` implements a minimal identity-based marking primitive used in graph traversals and temporary visitation state across the automaton code.

## Important APIs/data structures
`type t = unit ref` makes a mark an allocated cell whose identity matters. `fresh = ref`, `same = (==)`, and `none = fresh()` form the full API.

## Control flow
There is no complex flow: callers create a fresh mark, write it into mutable nodes, and test pointer identity with `same` during traversals.

## Dependencies
It uses only core OCaml reference semantics.

## Integration points
`item.ml` and `lr1.ml` use marks during closure traversal, DFS numbering, and reverse reachability. Because marks are allocation-based, they avoid explicit integer counters or global visit epochs.

## Risks
This representation is intentionally simple but not serializable or comparable structurally. Any accidental use of structural equality instead of physical equality would break traversal semantics.

## Test/build signals
The signal is indirect: graph algorithms that reuse transient marks should behave deterministically without clearing whole graphs between passes.
