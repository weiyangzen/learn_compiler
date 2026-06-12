# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-expect-5.c

## Purpose
Verifies that nested or compound `__builtin_expect` hints stay attached to the intended conditions through tree forward propagation.

## Important APIs/Data Structures
- Builtins referenced directly: `__builtin_expect`.
- Important API is `__builtin_expect`, used both as an outer branch-probability hint and, in one variant, nested inside the boolean expression.

## Control Flow
Each file contains a single `if` whose condition is a compound boolean expression wrapped in `__builtin_expect`. The pass under observation should preserve the hint structure while forward-propagating the boolean expression into GIMPLE branches.

## Dependencies
- This file is mostly self-contained and relies on GCC builtin knowledge plus DejaGnu directives rather than project-local libraries.
- Semantic dependencies include GCC builtin handling for `__builtin_expect`.
- Pass dependencies are encoded in the requested options/dumps, e.g. { dg-options "-O2 -fdump-tree-forwprop" }.

## Integration Points
- Integrates directly with the GCC testsuite harness through `dg-do`, `dg-options`, and one or more `scan-tree-dump*` checks on a specific optimization pass output.

## Risks
- The file is small, so the practical risk is mostly that future optimizer rewrites change dump spelling or prove slightly different facts than the regexp expects.

## Test/Build Signals
- Harness directives: { dg-do compile } | { dg-options "-O2 -fdump-tree-forwprop" }.
- Primary verification signals: { dg-final { scan-tree-dump-times { if } 2 "forwprop1"} } | { dg-final { scan-tree-dump {builtin_expect[^\n]*, 0\);\n[^\n]*if} "forwprop1"} } | { dg-final { scan-tree-dump {builtin_expect[^\n]*, 1\);\n[^\n]*if} "forwprop1"} }.
