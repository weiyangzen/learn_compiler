# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvfcmp_saf_s.c

## Purpose
This source validates the LASX `saf` compare predicate for both single-precision and double-precision vector lanes. The file is named for `__lasx_xvfcmp_saf_s`, but it also includes `__lasx_xvfcmp_saf_d` cases so the compiler's handling of the same predicate is checked across both element widths.

## Important APIs and Data Structures
- `__lasx_xvfcmp_saf_s(__m256, __m256)` produces an integer mask from eight float-lane comparisons.
- `__lasx_xvfcmp_saf_d(__m256d, __m256d)` produces an integer mask from four double-lane comparisons.
- `ASSERTEQ_64` validates the generated mask against `__m256i_result`.
- The vectors are treated as raw storage, with scalar constants written directly into lane slots via casts to `int *` and `unsigned long *`.

## Control Flow
`main` is purely procedural. Each block initializes inputs, assigns the expected result mask, calls the target intrinsic, and checks the returned mask. The single-precision `saf` cases run first, followed by double-precision `saf` cases at the end of the file, and `main` exits with `0`.

## Dependencies
- `../simd_correctness_check.h` provides the equality assertion macro.
- `<lasxintrin.h>` provides the LASX intrinsic definitions.
- The DejaGnu directive enables LASX and disables strict-aliasing assumptions that would otherwise make the lane writes undefined under optimization.

## Integration Points
The file is part of GCC's LoongArch LASX target regression suite. It depends on the shared SIMD correctness harness for failure reporting and on GCC's intrinsic lowering machinery for mapping the builtin calls to target instructions. Because every case is written as a full semantic check, it integrates at the level of observable results rather than textual assembly matching.

## Risks
- Coverage is strongly mask-oriented and mostly checks that the predicate produces zero masks for the chosen patterns, so positive-match scenarios are comparatively limited.
- The heavy repetition makes maintenance error-prone; expected masks can be copied forward incorrectly without structural protection.
- `_d` coverage being colocated in an `_s` file increases the chance of partial edits that unintentionally narrow test scope.

## Test and Build Signals
- Compile signal: `-mlasx -w -fno-strict-aliasing` is required by the file header.
- Runtime signal: 20 `ASSERTEQ_64` validations exercise both `__lasx_xvfcmp_saf_s` and `__lasx_xvfcmp_saf_d`.
- Success signal: the test returns `0` only if every expected 64-bit chunk of the compare mask matches.
