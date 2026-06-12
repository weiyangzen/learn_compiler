# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfsqrt_s.c

## Purpose
This source validates the single-precision counterparts of the sqrt/rsqrt/reciprocal family: `__lsx_vfsqrt_s`, `__lsx_vfrsqrt_s`, and `__lsx_vfrecip_s`. It checks four float lanes across zeros, NaNs, negatives, infinities, and estimate-style outputs.

## Important APIs/Data Structures
- `__lsx_vfsqrt_s(__m128)`: float square root.
- `__lsx_vfrsqrt_s(__m128)`: float reciprocal square root.
- `__lsx_vfrecip_s(__m128)`: float reciprocal.
- `__m128`: vector storage for operands and expected outputs.
- `ASSERTEQ_32(__LINE__, expected, actual)`: exact four-lane comparison.
- Raw `int *` lane stores preserve exact float payloads.

## Control Flow
- The file begins with `vfsqrt_s` cases.
- It then moves to a longer `vfrsqrt_s` block.
- The final block tests `vfrecip_s`.
- Each case is explicit and independent: initialize, call, assert.

## Dependencies
- `../simd_correctness_check.h`.
- `<lsxintrin.h>`.
- GCC testsuite `dg-options`.

## Integration Points
- Serves the LoongArch LSX backend regression suite.
- Groups three related float unary operations in one file, likely mirroring common backend lowering families.
- Exact expected payloads exercise both arithmetic behavior and handling of special float encodings.

## Risks
- The filename understates the actual scope, which includes rsqrt and reciprocal.
- Reciprocal and rsqrt outputs may reflect target-specific approximation semantics; that can make future semantic shifts appear as regressions.
- The use of raw encodings instead of readable floats raises the maintenance cost.

## Test/Build Signals
- Compiled with `-mlsx -w -fno-strict-aliasing`.
- Uses `ASSERTEQ_32` immediately after each call.
- A pass indicates correct lowering and current expected LSX behavior for the entire float sqrt/rsqrt/reciprocal group.
