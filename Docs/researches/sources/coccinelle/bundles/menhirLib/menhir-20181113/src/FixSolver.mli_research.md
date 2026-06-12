# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/FixSolver.mli

## Purpose
Defines the constrained public API for the union-based fixed-point solver.

## Important APIs/data structures
The `Make` functor exports abstract `variable` and `property` types and a single imperative constructor `create`. The returned triple separates constraint recording from final solving.

## Control flow
The interface expresses a two-phase workflow: add `property <= variable` and `variable <= variable` constraints, then call the returned thunk to obtain the final valuation.

## Dependencies
Depends on `Fix.IMPERATIVE_MAPS` and a property implementation that adds `union` to the `Fix.PROPERTY` contract.

## Integration points
This signature is appropriate for lightweight dataflow-style analyses that only need join-based lower bounds.

## Risks
The API makes it easy to keep adding constraints after solving logic has been captured, so callers must impose their own lifecycle discipline if they need immutability after solve.

## Test/build signals
Type-checking the functor application and successful downstream solving are the practical signals for this interface.
