# Research: sources/gcc/gcc/m2/gm2-compiler/M2Optimize.def

## Purpose
`M2Optimize` provides lightweight optimization passes over the compiler's quadruple IR. Its scope is intentionally narrow: fold redundant branches, cull unreachable procedures, and expose reachability state for debugging.

## Important APIs/data structures
The exported surface is small: `FoldBranches(start, end)`, `RemoveProcedures(scope)`, and `DisplayReachable`. The public API reveals that optimization works over `CARDINAL`-identified quad ranges and symbol scopes rather than exposing a first-class IR structure here.

## Control flow
The implied sequence is "generate quads first, optimize second." `FoldBranches` operates on a bounded quad interval, which suggests it is used after a scope or file has been emitted. `RemoveProcedures` likely runs after reference discovery so dead procedures can be deleted or skipped, and `DisplayReachable` is a debug-time inspection hook around that reachability analysis.

## Dependencies
There are no explicit imports in the definition file, but the comments tie the module directly to the quadruple representation. The `start`, `end`, and `scope` arguments imply hidden dependencies on `M2Quads` numbering and the symbol/scope system.

## Integration points
This module fits between IR construction and later code generation. It is likely driven by option state such as optimization flags and feeds cleaner quad streams to downstream code generation or analysis passes.

## Risks
Because the interface works on raw numeric ranges, callers must supply consistent boundaries. Running it too early, before all references are known, could delete still-needed procedures or collapse branches around unresolved control flow.

## Test/build signals
The main signals are the explicit separation between branch folding and dead-procedure removal, and the presence of a dedicated debug printer for reachability. Successful integration should be visible through reduced redundant gotos and stable scope-level quad ranges.
