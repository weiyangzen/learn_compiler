# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvfmadd_s.c

## Purpose
This file is the single-precision counterpart to `lasx-xvfmadd_d.c`. It tests `__lasx_xvfmadd_s` and `__lasx_xvfmsub_s` using packed float lanes and exact 32-bit result comparisons.

## Important APIs/data structures
- `__lasx_xvfmadd_s(__m256, __m256, __m256)`: fused multiply-add on float lanes.
- `__lasx_xvfmsub_s(__m256, __m256, __m256)`: fused multiply-subtract on float lanes.
- `__m256`: source and result vector type for single-precision lanes.
- `ASSERTEQ_32`: exact 32-bit lane comparison helper.

## Control flow
`main` is a long straight-line list of cases. The first section exercises `xvfmadd_s`; the later section switches to `xvfmsub_s`. As in the double-precision file, many cases deliberately set one operand to zero so that backend mistakes in operand routing, lane masking, or sign handling become obvious. The file also includes mixed zero/nonzero lane layouts, all-ones patterns, and selected finite payloads that distinguish one lane from another. Each case initializes three operand vectors, defines an expected output vector, calls the intrinsic, and asserts exact equality.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- DejaGnu options `-mlasx -w -fno-strict-aliasing`

## Integration points
This file complements the double fused-operation test by covering the float-width lowering path. Since GCC often has separate expanders or machine descriptions for float and double vector ops, this file is important for catching width-specific regressions that would be invisible in `xvfmadd_d.c`.

## Risks
- The file is large and repetitive, which is good for regression resistance but hard to review manually.
- Exact bit checks mean even benign changes in canonical NaN handling or special-case selection will fail the test.
- Heavy use of zero-multiplicand cases means the suite is stronger on operand plumbing than on numerically subtle fused-rounding differences between fused and unfused computation.

## Test/build signals
- Build signal: requires LASX single-precision fused arithmetic intrinsic support.
- Runtime signal: both `xvfmadd_s` and `xvfmsub_s` are exercised across many lane configurations with exact bit checks.
- Width signal: this is explicitly the float-lane complement to the double-precision fused arithmetic test.
