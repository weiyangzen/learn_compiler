# Research: sources/gcc/gcc/m2/gm2-compiler/M2Scope.def

## Purpose
`M2Scope` derives the subsets of quadruples belonging to a given outer scope. It gives later analyses a way to iterate contiguous quad blocks without understanding the full IR layout.

## Important APIs/data structures
The main abstract type is `ScopeBlock`. Callback types `ScopeProcedure2` and `ScopeProcedure3` allow clients to consume block boundaries or boundary-plus-scope style metadata. The lifecycle API is `InitScopeBlock`, `KillScopeBlock`, `ForeachScopeBlockDo2`, and `ForeachScopeBlockDo3`.

## Control flow
Clients create a `ScopeBlock` for an outer scope, iterate all contiguous quad blocks with a callback, then destroy the derived structure. The existence of two callback signatures suggests reuse by multiple analyses with slightly different information needs.

## Dependencies
No imports are exposed, but the interface depends directly on the quad stream and scope numbering established elsewhere. It is therefore a structural helper around `M2Quads`.

## Integration points
This module is a natural dependency for dataflow analyses, optimization passes, and uninitialized-variable checking, all of which need per-scope quad slices.

## Risks
Because the data structure is abstract, correctness depends on the implementation accurately finding scope boundaries. Callers also need to destroy `ScopeBlock` instances to avoid retaining analysis state longer than intended.

## Test/build signals
The init/iterate/destroy lifecycle is explicit and testable. Good signals include stable block partitioning for procedures/modules and correct callback sequencing across contiguous quad regions.
