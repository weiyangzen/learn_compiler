# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfmaxa_s.c

## Purpose
This source tests the single-precision absolute comparison family: `__lsx_vfmaxa_s` and `__lsx_vfmina_s`. It validates four-lane selection based on absolute magnitude rather than signed ordering.

## Important APIs/Data Structures
- `__lsx_vfmaxa_s(__m128, __m128)`: absolute-value max on float lanes.
- `__lsx_vfmina_s(__m128, __m128)`: absolute-value min on float lanes.
- `__m128`: operand/result vector type.
- `ASSERTEQ_32(__LINE__, expected, actual)`: bitwise validation of four lanes.
- Raw `int *` stores inject precise float encodings.

## Control Flow
- A sequence of `vfmaxa_s` cases appears first.
- The file then switches to `vfmina_s`.
- Each case writes both operands, writes the expected result, invokes the intrinsic, and checks the output immediately.
- Control flow is completely linear.

## Dependencies
- `../simd_correctness_check.h`.
- `<lsxintrin.h>`.
- DejaGnu directives from `dg-options`.

## Integration Points
- Part of the GCC LoongArch LSX regression set.
- Exercises absolute-comparison lowering for float vectors and lane independence.
- Complements the double variant while also covering float-specific payload patterns.

## Risks
- The file name hides the inclusion of `vfmina_s`.
- Expected behavior is encoded through hex payloads, making review more difficult than with human-readable float constants.
- Exact comparisons can fail on backend changes to special-value selection rules even when numerical intuition is unchanged.

## Test/Build Signals
- Uses `-mlsx -w -fno-strict-aliasing`.
- `ASSERTEQ_32` offers exact line attribution on failure.
- A pass indicates correct handling of both float absolute-max and absolute-min intrinsics.
