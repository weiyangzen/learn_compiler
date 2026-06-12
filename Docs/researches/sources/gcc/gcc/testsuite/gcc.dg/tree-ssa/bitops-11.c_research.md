# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/bitops-11.c

## Purpose
Exercises tree-SSA bitwise simplification patterns and verifies the optimized GIMPLE uses the expected reduced set of bit operations and comparisons.

## Important APIs/Data Structures
- Preprocessor scaffolding: `BIT_OPERATIONS`.
- The effective data model is scalar SSA values (`_Bool`, integer scalars, or vectors in the vector-specific tests) chosen to trigger canonical tree-SSA simplifications.

## Control Flow
The functions are tiny single-block computations set up to expose a specific simplification. The end of the file validates whether branches, temporaries, and specific GIMPLE opcodes survived optimization.

## Dependencies
- This file is mostly self-contained and relies on GCC builtin knowledge plus DejaGnu directives rather than project-local libraries.
- Pass dependencies are encoded in the requested options/dumps, e.g. { dg-options "-O1 -fdump-tree-optimized-raw -Wno-psabi" }.

## Integration Points
- Integrates directly with the GCC testsuite harness through `dg-do`, `dg-options`, and one or more `scan-tree-dump*` checks on a specific optimization pass output.

## Risks
- The main regression risk is over-aggressive simplification that changes signedness, promotion, or `_Bool` semantics while still making the dump look smaller.
- Target-specific type support is part of the risk surface here; changes in vector lowering or `_BitInt` enablement can fail the test even when generic scalar optimizations are unchanged.

## Test/Build Signals
- Harness directives: { dg-do compile } | { dg-options "-O1 -fdump-tree-optimized-raw -Wno-psabi" }.
- Primary verification signals: { dg-final { scan-tree-dump-not   "bit_and_expr, "   "optimized" } } | { dg-final { scan-tree-dump-not   "bit_ior_expr, "   "optimized" } } | { dg-final { scan-tree-dump-not   "bit_xor_expr, "   "optimized" } } | { dg-final { scan-tree-dump-not   "negate_expr, "    "optimized" } } | { dg-final { scan-tree-dump-times "plus_expr, " 1 "optimized" } }.
