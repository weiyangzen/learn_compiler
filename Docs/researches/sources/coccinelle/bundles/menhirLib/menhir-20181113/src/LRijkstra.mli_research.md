# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/LRijkstra.mli

## Purpose
Defines the public wrapper for Menhir's `--list-errors` analysis.

## Important APIs/data structures
Exports `Run(X)` parameterized by `verbose` and optional `statistics`. The result signature is intentionally empty because the module performs side effects, mainly writing `.messages` output.

## Control flow
The interface makes it clear that invoking the functor runs the analysis and emits output, rather than returning structured data.

## Dependencies
Depends conceptually on the grammar/automaton environment but does not expose those details here.

## Integration points
Used by higher-level CLI code to trigger error-list generation with configurable diagnostics.

## Risks
The side-effect-only design makes composition harder and encourages whole-analysis execution at functor application time.

## Test/build signals
Compilation and observable `.messages`/statistics output are the meaningful signals.
