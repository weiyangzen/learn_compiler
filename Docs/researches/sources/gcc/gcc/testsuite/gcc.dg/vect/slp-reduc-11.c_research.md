# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/slp-reduc-11.c

## Purpose
Acts as a compile-only loop-aware SLP reduction test regression. The source is meant to drive GCC into a specific vectorizer transformation or dump message without needing to run a binary. It validates loop-aware SLP handling of parallel accumulators or reductions while preserving the required fold order and semantics.

## Important APIs/Data Structures
- Named functions in the file are `dotprod`

## Control Flow
- The file contains 1 explicit loop construct(s). A common pattern is setup, one or more target loops that expose SLP candidates, and a final scalar verification loop guarded by `#pragma GCC novector` in executable tests.

## Dependencies
- Target gating depends on `dg-require-effective-target vect_double`

## Integration Points
- Its main testsuite contract is with GCC vectorizer dumps: the `dg-final` directives check loop counts, SLP pack formation, permutation nodes, or lane-load/store markers after compilation.

## Risks
- The file already records expected-failure cases in its directives, which signals deliberate variation across targets, vector lengths, or alignment models and makes exact dump strings fragile.
- Vector-length-sensitive sizing or predicates make this testcase brittle across fixed-length and variable-length back ends; a valid optimization change can alter the observed loop or pack counts.

## Test/Build Signals
- Mode is defined by `dg-do compile`.
- Primary success signals come from `dg-final` dump checks such as `dg-final { scan-tree-dump "vectorizing stmts using SLP" "vect" { xfail vect_variable_length } }`; `dg-final { scan-tree-dump "vectorized 1 loops" "vect" }`
