# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/bitwise-sink.c

## Purpose
Verifies that XOR with one on `_Bool` is sunk/canonicalized into a single complement-style operation in optimized form.

## Important APIs/Data Structures
- This file is small and centered on one or two test functions rather than reusable runtime data structures.

## Control Flow
The function simply returns `x ^ 1` on a boolean input. The test observes whether tree-SSA rewrites that expression into a single complement-style boolean operation.

## Dependencies
- This file is mostly self-contained and relies on GCC builtin knowledge plus DejaGnu directives rather than project-local libraries.
- Pass dependencies are encoded in the requested options/dumps, e.g. { dg-options "-O2 -fdump-tree-optimized" }.

## Integration Points
- Integrates directly with the GCC testsuite harness through `dg-do`, `dg-options`, and one or more `scan-tree-dump*` checks on a specific optimization pass output.

## Risks
- The main regression risk is over-aggressive simplification that changes signedness, promotion, or `_Bool` semantics while still making the dump look smaller.

## Test/Build Signals
- Harness directives: { dg-do compile } | { dg-options "-O2 -fdump-tree-optimized" }.
- Primary verification signals: { dg-final { scan-tree-dump-times "~x" 1 "optimized" } }.
