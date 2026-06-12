# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/bool-minus-2.c

## Purpose
Tests canonicalization of boolean arithmetic written as `1 - x` into direct logical/bitwise boolean forms without explicit subtraction.

## Important APIs/Data Structures
- The effective data model is scalar SSA values (`_Bool`, integer scalars, or vectors in the vector-specific tests) chosen to trigger canonical tree-SSA simplifications.

## Control Flow
Each function expands boolean negation through arithmetic subtraction, then combines the results with `&` before subtracting from one again. The optimized control/data flow should eliminate literal subtraction and express the same logic as direct boolean combination.

## Dependencies
- This file is mostly self-contained and relies on GCC builtin knowledge plus DejaGnu directives rather than project-local libraries.
- Pass dependencies are encoded in the requested options/dumps, e.g. { dg-options "-O2 -fdump-tree-optimized" }.

## Integration Points
- Integrates directly with the GCC testsuite harness through `dg-do`, `dg-options`, and one or more `scan-tree-dump*` checks on a specific optimization pass output.

## Risks
- The main regression risk is over-aggressive simplification that changes signedness, promotion, or `_Bool` semantics while still making the dump look smaller.

## Test/Build Signals
- Harness directives: { dg-options "-O2 -fdump-tree-optimized" }.
- Primary verification signals: { dg-final { scan-tree-dump-times "1 - " 0 "optimized" } } | { dg-final { scan-tree-dump-times "~a" 0 "optimized" } } | { dg-final { scan-tree-dump-times "~b" 0 "optimized" } } | { dg-final { scan-tree-dump-times "a_\[0-9\]+.D. \\\| b_\[0-9\]+.D." 3 "optimized" } }.
