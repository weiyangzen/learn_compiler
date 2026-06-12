# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/branchless-cond-add.c

PR context: `tree-optimization/110155`.

## Purpose
Checks if-conversion of a conditional add pattern into branchless arithmetic/bitwise code at the tree-SSA level.

## Important APIs/Data Structures
- The effective data model is scalar SSA values (`_Bool`, integer scalars, or vectors in the vector-specific tests) chosen to trigger canonical tree-SSA simplifications.

## Control Flow
The functions compute a condition from `(x & 1)` and select between an unmodified operand and one combined with `z` using `+`, `^`, or `|`. The test expects if-conversion to replace explicit branches with arithmetic masking, so the optimized dump should still show arithmetic/mask ops but no `if`.

## Dependencies
- This file is mostly self-contained and relies on GCC builtin knowledge plus DejaGnu directives rather than project-local libraries.
- Pass dependencies are encoded in the requested options/dumps, e.g. { dg-options "-O2 -fdump-tree-optimized" }.

## Integration Points
- Integrates directly with the GCC testsuite harness through `dg-do`, `dg-options`, and one or more `scan-tree-dump*` checks on a specific optimization pass output.

## Risks
- The main regression risk is over-aggressive simplification that changes signedness, promotion, or `_Bool` semantics while still making the dump look smaller.

## Test/Build Signals
- Harness directives: { dg-do compile } | { dg-options "-O2 -fdump-tree-optimized" }.
- Primary verification signals: { dg-final { scan-tree-dump-times " \\\*" 2 "optimized" } } | { dg-final { scan-tree-dump-times " \\\+ " 2 "optimized" } } | { dg-final { scan-tree-dump-times " & " 2 "optimized" } } | { dg-final { scan-tree-dump-not "if " "optimized" } }.
