# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/InfiniteArray.ml

## Purpose
Implements grow-on-demand arrays with a default value.

## Important APIs/data structures
`'a t` stores a default element, mutable backing array, and `extent`, the highest written index plus one. The public operations are `make`, `get`, `set`, `extent`, and `domain`.

## Control flow
`ensure` grows the underlying array by repeated doubling until an index fits. `get` and `set` both call `ensure`, so reads past the current physical length expand the table with default values. `set` also updates logical extent, while `domain` returns only the written prefix.

## Dependencies
Uses standard `Array` operations only.

## Integration points
`RowDisplacement.ml` uses this structure as a sparse, appendable backing store while fitting compressed rows.

## Risks
Reads can allocate because `get` grows the table, which is unusual for array semantics. Very large indices can trigger large allocations due to doubling.

## Test/build signals
Correctness is normally exercised indirectly through row-displacement compression and any other client depending on extent tracking.
