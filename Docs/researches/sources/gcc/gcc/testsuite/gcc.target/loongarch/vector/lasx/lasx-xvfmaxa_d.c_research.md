# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvfmaxa_d.c

## Purpose
This file verifies absolute-value-based maximum and minimum selection for double-precision LASX lanes. It tests `__lasx_xvfmaxa_d` and `__lasx_xvfmina_d`, where selection is based on magnitude rather than ordinary signed ordering.

## Important APIs/data structures
- `__lasx_xvfmaxa_d(__m256d, __m256d)`: chooses the operand with larger absolute value per lane.
- `__lasx_xvfmina_d(__m256d, __m256d)`: chooses the operand with smaller absolute value per lane.
- `__m256d`: source/result vector type.
- `ASSERTEQ_64`: exact 64-bit lane checker.

## Control flow
The file has two main phases. The first covers `xvfmaxa_d`, including zeros versus nonzeros, small magnitudes, special values such as negative infinity encodings, and cases where the sign differs but the magnitude comparison should dominate. The second half switches to `xvfmina_d` and repeats this style for minimum-by-absolute-value selection. Each phase is a flat list of explicit test vectors and expected outputs.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- DejaGnu options `-mlasx -w -fno-strict-aliasing`

## Integration points
This file covers a more specialized part of the floating selection intrinsic set than ordinary max/min. It depends on the backend honoring absolute-value comparison semantics, not just reusing ordinary compare/select logic. It pairs with `lasx-xvfmaxa_s.c` for the float-width path.

## Risks
- Absolute-value selection semantics are easy to confuse with ordinary max/min; backend regressions here could silently pass simpler tests while failing this file.
- Several cases involve raw special-value encodings, so failures may be due to sign, magnitude, or exceptional-value policy rather than only absolute comparison.
- The file’s brevity compared with the `_s` variant means it may miss some float/double-specific corner combinations.

## Test/build signals
- Build signal: LASX absolute max/min intrinsics must be present and compilable.
- Runtime signal: both absolute-max and absolute-min paths are covered with exact 64-bit assertions.
- Semantic signal: cases that compare zeros, signed values, and infinities indicate this file is specifically aimed at magnitude-based selection correctness.
