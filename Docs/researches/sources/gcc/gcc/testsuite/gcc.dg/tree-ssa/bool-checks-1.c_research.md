# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/bool-checks-1.c

PR context: `tree-optimization/95923`.

## Purpose
Verifies that a decision tree over `_Bool` inputs collapses to a single combined check instead of a ladder of negations and branches.

## Important APIs/Data Structures
- The effective data model is scalar SSA values (`_Bool`, integer scalars, or vectors in the vector-specific tests) chosen to trigger canonical tree-SSA simplifications.

## Control Flow
The source is a short cascade of three `if` checks over all false-valued input combinations. Optimization is expected to collapse the cascade into a single expression that returns the conjunction of the boolean inputs.

## Dependencies
- This file is mostly self-contained and relies on GCC builtin knowledge plus DejaGnu directives rather than project-local libraries.
- Pass dependencies are encoded in the requested options/dumps, e.g. { dg-options "-O1 -fdump-tree-optimized-raw" }.

## Integration Points
- Integrates directly with the GCC testsuite harness through `dg-do`, `dg-options`, and one or more `scan-tree-dump*` checks on a specific optimization pass output.

## Risks
- The main regression risk is over-aggressive simplification that changes signedness, promotion, or `_Bool` semantics while still making the dump look smaller.

## Test/Build Signals
- Harness directives: { dg-do compile } | { dg-options "-O1 -fdump-tree-optimized-raw" }.
- Primary verification signals: { dg-final { scan-tree-dump-times "bit_and_expr," 1 "optimized"} } | { dg-final { scan-tree-dump-not   "bit_not_expr,"   "optimized"} } | { dg-final { scan-tree-dump-not   "bit_ior_expr,"   "optimized"} } | { dg-final { scan-tree-dump-not   "bit_xor_expr,"   "optimized"} } | { dg-final { scan-tree-dump-not   "eq_expr,"    "optimized"} } | { dg-final { scan-tree-dump-not   "ne_expr,"    "optimized"} }.
