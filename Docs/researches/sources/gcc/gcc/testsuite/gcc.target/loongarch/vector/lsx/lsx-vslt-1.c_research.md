# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vslt-1.c

## Purpose
This file is a runtime correctness test for signed LSX less-than compares. It validates `__lsx_vslt_b`, `__lsx_vslt_h`, `__lsx_vslt_w`, and `__lsx_vslt_d` by checking the lane-mask results for many signed operand combinations.

## Important APIs/data structures
- `__m128i`: primary vector type for operand and mask storage.
- `__lsx_vslt_b`, `__lsx_vslt_h`, `__lsx_vslt_w`, `__lsx_vslt_d`: signed less-than intrinsics under test.
- `ASSERTEQ_64(__LINE__, expected, actual)` from the shared SIMD correctness harness.
- Expected outputs are compare masks packed into 128-bit vectors.

## Control flow
`main` is a long straight-line series of 46 compare checks:
1. Initialize two operand vectors and an expected mask.
2. Call a signed `vslt_*` intrinsic.
3. Validate with `ASSERTEQ_64`.

The cases cover equal lanes, less-than lanes, greater-than lanes, and mixed-lane situations. The test’s size indicates it is one of the broader compare regressions in this subset.

## Dependencies
- `../simd_correctness_check.h`.
- `<lsxintrin.h>`.
- DejaGnu compile flags `-mlsx -w -fno-strict-aliasing`.

## Integration points
- Covers the strict signed comparison family and pairs naturally with `lsx-vslt-2.c`, the unsigned version.
- Validates mask-generation semantics that are widely reused by optimized vector code.
- Integrated as a normal executable GCC testsuite case for the LoongArch LSX target.

## Risks
- Signed compare bugs can be data-dependent and may still hide outside the chosen examples.
- Large hand-authored mask tables are cumbersome to maintain.
- As with the rest of this directory, the vector initialization style depends on alias-relaxed compilation.

## Test/build signals
- Runtime test using `-mlsx -w -fno-strict-aliasing`.
- Contains 46 `ASSERTEQ_64` checks.
- Covers signed strict less-than across all four lane widths.
- Passing means every sampled signed comparison returned the expected per-lane mask.
