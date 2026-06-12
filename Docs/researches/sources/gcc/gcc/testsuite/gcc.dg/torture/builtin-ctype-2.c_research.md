# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-ctype-2.c

## Purpose
Checks that GCC constant-folds and rewrites specific ctype operations correctly, especially `isascii`, `toascii`, and `isdigit`.

## Important APIs/Data Structures
`TEST_CTYPE_CST_TRUE/FALSE` and `TEST_TOCTYPE_CST_TRUE/FALSE` assert compile-time truth tables for constant arguments. The body of `test(int i)` also compares `isascii(i)`, `toascii(i)`, and `isdigit(i)` against the explicit expressions GCC is expected to synthesize.

## Control Flow
Under `__OPTIMIZE__`, `test` expands a list of constant cases and three variable-expression rewrite checks. `main` returns immediately; the unresolved `link_failure_*` functions provide the link-time oracle.

## Dependencies
The file depends on recognized ctype builtins, optimization, and the unresolved `link_failure_var`/`link_failure_*` symbols.

## Integration Points
This is both a constant-folder and builtin-lowering regression. It checks that GCC knows exact ranges for specific ctype functions and can rewrite variable forms to simple integer expressions.

## Risks
The test is narrow and intentionally hardcodes ASCII-oriented identities. If GCC’s builtin recognition or locale assumptions change, the expected rewrites may need adjustment.

## Test/Build Signals
`dg-do link` means all failure references must be optimized away. The file is only meaningful in optimized builds because the interesting transformations are guarded by `__OPTIMIZE__`.
