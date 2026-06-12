# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvffint-1.c

## Purpose
This file tests signed integer-to-floating conversion intrinsics in LASX. It covers 64-bit signed integer to double (`__lasx_xvffint_d_l`), 32-bit signed integer to float (`__lasx_xvffint_s_w`), and the paired long-to-float packing form (`__lasx_xvffint_s_l`).

## Important APIs/data structures
- `__lasx_xvffint_d_l(__m256i)`: converts signed 64-bit integer lanes to double-precision lanes.
- `__lasx_xvffint_s_w(__m256i)`: converts signed 32-bit integer lanes to single-precision lanes.
- `__lasx_xvffint_s_l(__m256i, __m256i)`: converts signed 64-bit integer data into packed single-precision results using two input vectors.
- `__m256i`, `__m256`, `__m256d`: used as raw vectors and output carriers.
- `ASSERTEQ_64` and `ASSERTEQ_32`: compare exact output encodings.

## Control flow
The test runs as a straight-line `main`. It begins with repeated `xvffint_d_l` cases that cover `-1`, `0`, mixed 64-bit values, sign-extension-heavy patterns, and large positive integers that stress precision limits. It then switches to `xvffint_s_w`, using a similar pattern for signed 32-bit sources, including zero, negative values, and large magnitudes. The final section exercises `xvffint_s_l`, where two integer vectors are combined into float results. Every block follows the same sequence of raw initialization, expected-vector setup, intrinsic call, and assertion.

## Dependencies
- `../simd_correctness_check.h` for assertion helpers.
- `<lasxintrin.h>` for LASX vector types and intrinsic signatures.
- The file-level DejaGnu options enable LASX and suppress strict-aliasing assumptions required by the setup code.

## Integration points
This test sits at the boundary between integer vector semantics and floating conversion semantics in GCC’s LoongArch backend. It relies on the target header exposing all three conversion intrinsics and on the testsuite harness treating raw-bit equality as the contract. It complements the unsigned coverage in `lasx-xvffint-2.c`.

## Risks
- Large signed integers converted to float or double can expose rounding and precision-loss differences; the hard-coded results assume one exact backend interpretation.
- `xvffint_s_l` is structurally different from the one-input cases, so future maintainers must understand that the second source vector is part of the semantic contract, not incidental scaffolding.
- The file uses many repeated zero cases, which are useful as controls but make the test visually dense and harder to audit for missing edge categories.

## Test/build signals
- Build signal: the file is LASX-specific and will only compile in configurations with LoongArch LASX support.
- Runtime signal: signed conversion behavior is checked at both 64-bit-to-double and 32/64-bit-to-float widths.
- Coverage signal: the cases include negative values, all-ones values, large positive magnitudes, and mixed-lane patterns, which are the main failure surfaces for signed numeric conversion.
