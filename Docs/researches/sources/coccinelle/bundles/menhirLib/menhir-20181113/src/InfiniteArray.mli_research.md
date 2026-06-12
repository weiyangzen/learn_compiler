# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/InfiniteArray.mli

## Purpose
Defines the abstract interface for infinite arrays.

## Important APIs/data structures
Keeps `'a t` abstract and exposes `make`, `get`, `set`, `extent`, and `domain`.

## Control flow
The interface suggests standard array-like usage, but the implementation choice to auto-grow on both reads and writes is hidden behind this contract.

## Dependencies
None beyond standard array and integer types.

## Integration points
Used by `RowDisplacement.ml` and any other code wanting a default-filled, dynamically extending array.

## Risks
Callers cannot see from the signature that `get` may allocate and expand storage, so performance assumptions can be misleading.

## Test/build signals
Type-checking and correct behavior in `RowDisplacement` are the main signals.
