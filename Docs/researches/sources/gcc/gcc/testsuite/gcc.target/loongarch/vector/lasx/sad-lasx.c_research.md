# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/sad-lasx.c

## Purpose
This code-generation test checks that sum-of-absolute-differences loops over signed and unsigned bytes are recognized and mapped to LASX absolute-difference instructions.

## Important APIs/Data Structures
- Macro `TEST(SIGN)` declares two global input arrays and one reduction function.
- Generated functions `f_signed` and `f_unsigned` iterate over `N` byte elements and accumulate `__builtin_abs(a[i] - b[i])`.
- Expected instructions are `xvabsd.b` and `xvabsd.bu`.

## Control Flow
- Each generated function initializes `sum = 0`, loops from `0` to `N - 1`, computes an absolute difference, and accumulates it.
- There is no runtime check; backend pattern recognition is validated by scanning the assembler output.

## Dependencies
- LASX-enabled compilation with `-O3 -mlasx`.
- No additional headers are required because only builtins and plain arrays are used.

## Integration Points
- Tests vectorizer/pattern recognizer behavior on a common image-processing idiom.
- Distinguishes signed and unsigned byte handling via separate expected instructions.

## Risks
- The scalar source uses `__builtin_abs` on promoted integer expressions, so successful recognition depends on middle-end simplification quality.
- The test only confirms presence of the target instructions, not overall reduction strategy or performance quality.

## Test/Build Signals
- `scan-assembler {\txvabsd.bu\t}`.
- `scan-assembler {\txvabsd.b\t}`.
- Compile-only with `-O3`.
