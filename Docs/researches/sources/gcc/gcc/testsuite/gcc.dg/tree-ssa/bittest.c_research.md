# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/bittest.c

## Purpose
Checks that a shifted temporary used only for a masked bit test is rewritten into a direct test on the original shift amount.

## Important APIs/Data Structures
- This file is small and centered on one or two test functions rather than reusable runtime data structures.

## Control Flow
Both functions create a shifted temporary, test a fixed mask against it, and branch to `bar()`. The intended optimized flow bypasses the temporary bitvector and branches directly on a predicate over `abc123`.

## Dependencies
- This file is mostly self-contained and relies on GCC builtin knowledge plus DejaGnu directives rather than project-local libraries.
- Pass dependencies are encoded in the requested options/dumps, e.g. { dg-options "-O2 -fdump-tree-optimized" }.

## Integration Points
- Integrates directly with the GCC testsuite harness through `dg-do`, `dg-options`, and one or more `scan-tree-dump*` checks on a specific optimization pass output.

## Risks
- The main regression risk is over-aggressive simplification that changes signedness, promotion, or `_Bool` semantics while still making the dump look smaller.

## Test/Build Signals
- Harness directives: { dg-do compile } | { dg-options "-O2 -fdump-tree-optimized" }.
- Primary verification signals: { dg-final { scan-tree-dump-not "xyzpdq" "optimized"} } | { dg-final { scan-tree-dump-times "if .abc123" 2 "optimized"} }.
