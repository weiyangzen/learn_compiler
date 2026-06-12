# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/bitcmp-4.c

PR context: `tree-optimization/101590`.

## Purpose
Checks that GCC proves certain bitwise-and/bitwise-or comparisons are tautologically true and folds them to constant-one returns when the value-range conditions are safe.

## Important APIs/Data Structures
- Entry points under test: `f_and_le`, `f_or_ge`, `f_and_gt`, `f_or_lt`.
- The effective data model is scalar SSA values (`_Bool`, integer scalars, or vectors in the vector-specific tests) chosen to trigger canonical tree-SSA simplifications.

## Control Flow
Each function computes a derived value with `&` or `|` and immediately compares it to the original input. The whole test is the expected fold of that one comparison: either to `return 1;`, `return 0;`, or, in the signed negative-control case, to an unfused compare that remains in the optimized dump.

## Dependencies
- This file is mostly self-contained and relies on GCC builtin knowledge plus DejaGnu directives rather than project-local libraries.
- Pass dependencies are encoded in the requested options/dumps, e.g. { dg-options "-O2 -fdump-tree-optimized" }.

## Integration Points
- Integrates directly with the GCC testsuite harness through `dg-do`, `dg-options`, and one or more `scan-tree-dump*` checks on a specific optimization pass output.

## Risks
- The main regression risk is over-aggressive simplification that changes signedness, promotion, or `_Bool` semantics while still making the dump look smaller.

## Test/Build Signals
- Harness directives: { dg-do compile } | { dg-options "-O2 -fdump-tree-optimized" }.
- Primary verification signals: { dg-final { scan-tree-dump-times " > " 1 "optimized" } } | { dg-final { scan-tree-dump-times " < " 1 "optimized" } } | { dg-final { scan-tree-dump-times " <= " 1 "optimized" } } | { dg-final { scan-tree-dump-times " >= " 1 "optimized" } } | { dg-final { scan-tree-dump-times " & " 2  "optimized" } } | { dg-final { scan-tree-dump-times " \\\| " 2 "optimized" } }.
