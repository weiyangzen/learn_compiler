# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfmax_d.c

## Purpose
This file tests the double-precision LSX max/min family, not just `vfmax`: it covers both `__lsx_vfmax_d` and `__lsx_vfmin_d`. The goal is to lock down two-lane floating-point comparison behavior for normal values, zeros, negative patterns, and special encodings.

## Important APIs/Data Structures
- `__lsx_vfmax_d(__m128d, __m128d)`: per-lane max on doubles.
- `__lsx_vfmin_d(__m128d, __m128d)`: per-lane min on doubles.
- `__m128d`: operand/result storage.
- `ASSERTEQ_64(__LINE__, expected, actual)`: 64-bit lane comparison.
- Exact bit-pattern initialization via `unsigned long *`.

## Control Flow
- Cases for `vfmax_d` appear first.
- The file then switches to `vfmin_d`.
- Each case sets both inputs, sets the expected vector, invokes the intrinsic, and checks immediately.
- There is no iteration or helper factoring; the file is an ordered list of concrete regression scenarios.

## Dependencies
- `../simd_correctness_check.h`.
- `<lsxintrin.h>`.
- DejaGnu `dg-options` support.

## Integration Points
- Integrates with the GCC LoongArch LSX testsuite.
- Ensures correct backend lowering for floating-point compare/select instructions or instruction sequences.
- The paired max/min structure provides mirrored coverage for related backend paths in one file.

## Risks
- The filename suggests only `vfmax_d`, but `vfmin_d` is also validated here.
- Inputs are encoded as raw 64-bit patterns, so semantic intent is not always obvious without decoding.
- Bitwise assertions can be sensitive to NaN/sign-zero policy differences.
- Some cases are near-duplicate zero tests, so the file favors regression stability over compactness.

## Test/Build Signals
- Uses `-mlsx -w -fno-strict-aliasing`.
- Assertions run immediately after each intrinsic call, giving precise fault localization.
- A full pass confirms both max and min double intrinsics are accepted and behave as expected on LSX targets.
