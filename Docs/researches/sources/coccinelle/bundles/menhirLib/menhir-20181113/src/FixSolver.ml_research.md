# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/FixSolver.ml

## Purpose
Builds a simple inequality-constraint solver on top of `Fix.Make`.

## Important APIs/data structures
`expression` represents lower-bound formulas as `EBottom`, `ECon`, `EVar`, or `EJoin`. `constraint_` is an imperative map from variables to their accumulated lower-bound expression. The functor requires a property algebra that extends `Fix.PROPERTY` with `union`.

## Control flow
`consult` reads a variable's current expression, defaulting to `EBottom`. `evaluate` recursively interprets an expression in a valuation. `solve` packages the map as a fixed-point system and delegates to `Fix.Make(M)(P).lfp`. `create` returns an imperative triple: record constant-to-variable constraints, record variable-to-variable constraints, then finalize with a solver-producing closure.

## Dependencies
Depends directly on `Fix.ml` and a caller-supplied imperative map implementation. The solver itself is otherwise self-contained.

## Integration points
Useful for analyses where constraints are only unions of constants and variables. It is a thin domain-specific layer over the general fixed-point engine.

## Risks
Constraint representation is intentionally limited; more complex operations require extending the expression language. Repeated `EJoin` accumulation can build deep trees, so evaluation cost depends on how clients record constraints.

## Test/build signals
No embedded tests. Successful instantiation and stable solutions from downstream analyses are the main signals.
