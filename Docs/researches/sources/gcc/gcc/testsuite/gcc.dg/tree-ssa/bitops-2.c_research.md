# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/bitops-2.c

## Purpose
Exercises tree-SSA bitwise simplification patterns and verifies the optimized GIMPLE uses the expected reduced set of bit operations and comparisons.

## Important APIs/Data Structures
- Entry points under test: `main`.
- Preprocessor scaffolding: `DECLS`.
- Builtins referenced directly: `__builtin_abort`.
- The effective data model is scalar SSA values (`_Bool`, integer scalars, or vectors in the vector-specific tests) chosen to trigger canonical tree-SSA simplifications.

## Control Flow
Macro-generated helpers compute candidate identities in both ordinary and `volatile` forms. `main` exhaustively iterates the small boolean/input domain, compares paired implementations, aborts on mismatch, and the dump scans then verify that the non-volatile helpers collapsed to the intended bitwise form.

## Dependencies
- This file is mostly self-contained and relies on GCC builtin knowledge plus DejaGnu directives rather than project-local libraries.
- Semantic dependencies include GCC builtin handling for `__builtin_abort`.
- Pass dependencies are encoded in the requested options/dumps, e.g. { dg-options "-O -fdump-tree-optimized-raw" }.

## Integration Points
- Integrates directly with the GCC testsuite harness through `dg-do`, `dg-options`, and one or more `scan-tree-dump*` checks on a specific optimization pass output.
- Because this is a `dg-do run` test, it also integrates with the execution harness and uses `__builtin_abort`/return values to guard semantic equivalence before inspecting dumps.

## Risks
- The main regression risk is over-aggressive simplification that changes signedness, promotion, or `_Bool` semantics while still making the dump look smaller.
- Use of `volatile` anchors means minor optimizer reorderings can invalidate the intended observation points if a pass stops respecting those anchors in the same way.

## Test/Build Signals
- Harness directives: { dg-do run } | { dg-options "-O -fdump-tree-optimized-raw" }.
- Primary verification signals: { dg-final { scan-tree-dump-times "bit_not_expr," 1 "optimized"} } | { dg-final { scan-tree-dump-times "bit_and_expr," 3 "optimized"} } | { dg-final { scan-tree-dump-times "bit_ior_expr," 4 "optimized"} } | { dg-final { scan-tree-dump-times "eq_expr,"      4 "optimized"} } | { dg-final { scan-tree-dump-times "ne_expr,"      7 "optimized"} } | { dg-final { scan-tree-dump-not   "bit_xor_expr,"   "optimized"} }.
- Run-time signal includes successful completion without hitting `__builtin_abort` in the semantic equivalence harness.
