# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vffint-1.c

## Purpose
This file validates LSX integer-to-floating conversion instructions that widen 32-bit integer lanes into 64-bit double-precision results, separately testing high-half and low-half extraction from a source integer vector. It also includes one lane-pick helper call, likely to ensure surrounding code generation does not interfere with the conversion path.

## Important APIs/data structures
- `__lsx_vffinth_d_w` converts the high 32-bit lanes of an integer vector into doubles.
- `__lsx_vffintl_d_w` converts the low 32-bit lanes into doubles.
- `__lsx_vpickve2gr_w` extracts one 32-bit lane to a general register; in this file it is assigned to `int_out` but not used further.
- `__m128i` is the integer input container, `__m128d` is the floating result container, and `ASSERTEQ_64` checks the output.

## Control flow
`main` is a sequence of independent conversion cases. Each one sets a source integer vector and expected double vector, invokes either the high-half or low-half conversion intrinsic, and asserts. The cases cover zeros, positive values, negative values, and mixed-lane patterns to prove both numeric conversion and lane selection.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- `-mlsx -w -fno-strict-aliasing`

## Integration points
This test integrates into GCC's LoongArch LSX conversion suite and specifically checks the signed 32-bit to double conversion family. It is useful when backend lowering of lane-half variants changes or when register extraction helpers interact with vector code generation.

## Risks
- The unused `int_out` extraction looks incidental and may confuse maintainers about whether it is part of the real assertion story.
- Expected doubles are written as raw bits, so numeric intent is not obvious at a glance.
- Coverage is focused on lane-half selection and representative values, not on every edge of rounding behavior.

## Test/build signals
- Passing means both high-half and low-half signed int-to-double conversions match the expected IEEE encodings.
- A failure would likely indicate wrong lane selection, sign-extension problems, or incorrect integer-to-double lowering.
- Build success confirms the LSX signed widening conversion intrinsics are available.
