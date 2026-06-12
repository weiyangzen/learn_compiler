# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/Fix.mli

## Purpose
Specifies the public least-fixed-point solver API and the contracts required from maps and properties.

## Important APIs/data structures
Exposes `IMPERATIVE_MAPS`, `PROPERTY`, and `Make(M)(P)`. Within the functor, `valuation`, `rhs`, and `equations` model demand-driven monotone systems, and `lfp` returns the least valuation.

## Control flow
The signature emphasizes that `lfp` is lazy: constructing the valuation does not solve immediately; evaluation happens when the returned function is applied to a variable.

## Dependencies
Depends only on caller-supplied map and property implementations.

## Integration points
This interface is the abstraction boundary used by `FixSolver.ml` and any other analysis built on top of Menhir's lazy fixed-point machinery.

## Risks
The key semantic requirements are outside the type system: monotonicity, a least element, and the ascending chain condition. Violating them can silently produce divergence or unstable answers.

## Test/build signals
Compilation against this signature and successful convergence of clients are the practical signals that the contract is being honored.
