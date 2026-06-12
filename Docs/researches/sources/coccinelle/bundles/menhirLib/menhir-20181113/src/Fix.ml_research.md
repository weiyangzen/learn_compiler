# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/Fix.ml

## Purpose
Implements the lazy least-fixed-point engine described in "Lazy Least Fixed Points in ML". It computes monotone dataflow-style solutions on demand.

## Important APIs/data structures
The file defines `IMPERATIVE_MAPS` and `PROPERTY` contracts, an internal mutable `Graph` for dependency tracking, and the `Make(M)(P)` functor. Inside the functor, each variable maps to a graph node carrying a memoized `rhs` and current `property`. `permanent` stores stabilized values; `transient` stores active nodes.

## Control flow
`lfp` returns a valuation function instead of solving eagerly. The first query to `get` creates nodes via `node_for`, evaluates them with `solve`, records read dependencies through the `request` closure, then drains the `Workset` queue as changes propagate. `signal` invalidates observers by clearing successor edges and re-enqueuing them. `freeze` copies stabilized transient values into `permanent` and clears graph state after a run.

## Dependencies
Uses imperative maps supplied by the caller, OCaml `Queue`, and its own internal graph layer. Property monotonicity and ascending-chain termination are assumed, not verified.

## Integration points
`FixSolver.ml` is a direct client, building inequality solvers on top of this engine. Any Menhir analysis needing memoized demand-driven fixed points can instantiate the functor with custom properties.

## Risks
Correctness depends on client discipline: `rhs` functions must be monotone, must not call `request` after the interaction window, and should tolerate repeated evaluation. Recursive `solve node` discovery can grow the call stack on deep acyclic graphs. Reentrancy is blocked only by an assertion.

## Test/build signals
There are no local tests. The main signal is successful compilation and downstream analyses converging without nontermination or assertion failures.
