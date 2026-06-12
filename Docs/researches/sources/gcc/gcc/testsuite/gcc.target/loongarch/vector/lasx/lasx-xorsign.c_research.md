# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xorsign.c

## Purpose
This compile-only test checks that multiplying by `copysign(1, x)` is optimized into sign-bit masking/xor operations instead of floating-point multiplication on LASX vectors.

## Important APIs/Data Structures
- `my_xorsign(double *restrict a, double *restrict b, double *restrict c, int n)`.
- `my_xorsignf(float *restrict a, float *restrict b, float *restrict c, int n)`.
- Builtins `__builtin_copysign` and `__builtin_copysignf`.

## Control Flow
Both functions loop over `n` elements and compute `a[i] = b[i] * copysign(1, c[i])`. The desired optimizer path recognizes this as a sign-bit xor operation and lowers it to vector logical instructions.

## Dependencies
- `-O2 -ftree-vectorize -mlasx`.
- GCC vectorizer and sign-manipulation simplifier.
- LASX logical vector instructions.

## Integration Points
- Bridges standard math builtins to target-specific bitwise vector codegen.
- Pairs with the run test to cover both code shape and correctness.

## Risks
- The test checks for the presence of `xvand.v` and `xvxor.v`, but it does not constrain the full surrounding sequence.
- If the optimizer uses another equivalent logical formulation, the scan may need adjustment.

## Test/Build Signals
- Positive assembler scans require `xvand.v` and `xvxor.v`.
- Negative scan rejects `xvfmul`, confirming the multiply was optimized away.
