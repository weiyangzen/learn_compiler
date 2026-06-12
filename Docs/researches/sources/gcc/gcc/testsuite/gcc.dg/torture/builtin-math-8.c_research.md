# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-math-8.c

## Purpose
Tests `__builtin_constant_p` classification for `fma` builtins, making sure obviously constant safe cases are recognized while overflow/underflow-sensitive cases are not treated as compile-time constants.

## Important APIs/Data Structures
The file is just `main` plus `link_error`. It queries `__builtin_constant_p` on plain literals, `__builtin_fma`, `__builtin_fmaf`, and `__builtin_fmal` expressions using type max/min constants.

## Control Flow
`main` first checks that ordinary constants and `fma(1,1,1)` are seen as constants, then checks that extreme-value `fma` expressions are not. Any wrong classification calls `link_error`.

## Dependencies
The test depends on `__builtin_constant_p`, the `fma` family, and FP limit macros such as `__FLT_MAX__` and `__DBL_MIN__`.

## Integration Points
This is an optimizer/front-end constant-evaluation regression. It focuses on classification of expressions as constant-foldable, not just on the numeric result of folding.

## Risks
The file is intentionally tiny and narrow. It only samples a few edge cases, so broader constant-classification issues would need complementary tests.

## Test/Build Signals
`dg-do link` means GCC must fold the controlling conditions enough that `link_error` vanishes. There is no runtime behavior beyond that oracle.
