# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-cproj-1.c

## Purpose
Verifies compile-time folding of `cproj` for finite, infinite, and mixed infinite complex inputs, including sign preservation of zero-valued imaginary parts and preservation of side effects in nontrivial expressions.

## Important APIs/Data Structures
Macros `CPROJ*`, `CKSGN*`, `TEST_CST_INF`, `TEST_CST`, `TEST_IMAG_INF`, and `TEST_REAL_INF` encode the semantic rules for `cproj`. Side-effect variants use preincrement or comma expressions to ensure GCC does not fold away evaluation that must still occur.

## Control Flow
`foo` takes complex and scalar inputs but mostly uses constant or constructed expressions in macro expansions. It checks finite values that should remain unchanged, any argument with an infinite component that should project to `ZERO + INF`, and optimized side-effect cases. `main` just returns because link-time elimination of `link_error` is the oracle.

## Dependencies
The file depends on `__builtin_cproj*`, `__builtin_cimagf`, `__builtin_crealf`, `__builtin_copysignf`, IEEE infinity support, and optimization. DejaGnu requires `inf` plus IEEE-style options and skips `-O0`.

## Integration Points
This is a constant-folder regression for complex math builtins, specifically the special-case rules of `cproj`. It ties together complex constant evaluation and side-effect preservation.

## Risks
Signed zero handling is central here; a fold can be numerically right while still carrying the wrong sign in the imaginary component. The side-effect checks also guard against overaggressive constant folding that drops evaluation.

## Test/Build Signals
`dg-do link` means all `link_error` calls must disappear after optimization. The side-effect branches only participate under `__OPTIMIZE__`, which matches the file’s role as an optimizer regression.
