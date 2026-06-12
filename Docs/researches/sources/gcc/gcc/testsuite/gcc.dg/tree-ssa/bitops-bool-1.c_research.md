# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/bitops-bool-1.c

PR context: `tree-optimized/113186`.

## Purpose
Confirms forward propagation and optimized folding collapse a contradictory boolean/bitwise construction to a constant zero result.

## Important APIs/Data Structures
- The effective data model is scalar SSA values (`_Bool`, integer scalars, or vectors in the vector-specific tests) chosen to trigger canonical tree-SSA simplifications.

## Control Flow
The functions are tiny single-block computations set up to expose a specific simplification. The end of the file validates whether branches, temporaries, and specific GIMPLE opcodes survived optimization.

## Dependencies
- This file is mostly self-contained and relies on GCC builtin knowledge plus DejaGnu directives rather than project-local libraries.
- Pass dependencies are encoded in the requested options/dumps, e.g. { dg-options "-O1 -fdump-tree-optimized -fdump-tree-forwprop1" }.

## Integration Points
- Integrates directly with the GCC testsuite harness through `dg-do`, `dg-options`, and one or more `scan-tree-dump*` checks on a specific optimization pass output.

## Risks
- The file is small, so the practical risk is mostly that future optimizer rewrites change dump spelling or prove slightly different facts than the regexp expects.

## Test/Build Signals
- Harness directives: { dg-do compile } | { dg-options "-O1 -fdump-tree-optimized -fdump-tree-forwprop1" }.
- Primary verification signals: { dg-final { scan-tree-dump "return 0" "optimized" } } | { dg-final { scan-tree-dump "return 0" "forwprop1" } }.
