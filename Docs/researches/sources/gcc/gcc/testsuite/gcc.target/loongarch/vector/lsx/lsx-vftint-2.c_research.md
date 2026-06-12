# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vftint-2.c

## Purpose
This file tests the single-to-int64 LSX conversion family, split by low/high lane selection and multiple rounding modes. It covers low-lane and high-lane forms such as `__lsx_vftintl_l_s`, `__lsx_vftinth_l_s`, plus nearest/plus/minus/zero variants for low and high halves.

## Important APIs/Data Structures
- Low/High base conversions: `__lsx_vftintl_l_s`, `__lsx_vftinth_l_s`.
- Low-half rounding variants: `__lsx_vftintrnel_l_s`, `__lsx_vftintrpl_l_s`, `__lsx_vftintrml_l_s`, `__lsx_vftintrzl_l_s`.
- High-half rounding variants: `__lsx_vftintrneh_l_s`, `__lsx_vftintrph_l_s`, `__lsx_vftintrmh_l_s`, `__lsx_vftintrzh_l_s`.
- `__m128`: float input vector.
- `__m128i`: int64 output vector.
- `ASSERTEQ_64(__LINE__, expected, actual)`: checks the produced integer lanes.

## Control Flow
- The file is grouped by intrinsic family member, beginning with base low/high conversions and then progressing through low-half and high-half rounding variants.
- Each case populates float input lanes directly by raw 32-bit writes.
- The expected integer result is encoded into `__m128i_result`, the intrinsic is called, and the output is checked immediately.
- The function is a long but simple straight-line regression list.

## Dependencies
- `../simd_correctness_check.h`.
- `<lsxintrin.h>`.
- GCC testsuite option processing via `dg-options`.

## Integration Points
- Part of the LoongArch LSX target conversion regression suite.
- Connects float-vector inputs to 64-bit integer-vector outputs while also validating sub-lane selection semantics.
- The file likely exercises backend lowering paths that distinguish low-half versus high-half extraction before conversion.

## Risks
- This is one of the broadest files in the set, and its filename gives little hint of the number of bundled intrinsics.
- Because so many variants are grouped together, finding the relevant case by filename alone is difficult.
- Most values are encoded as raw payloads, making semantic review slow and error-prone.
- Exact integer expectations can be sensitive to backend policy for invalid or tiny floating-point inputs.

## Test/Build Signals
- Uses `-mlsx -w -fno-strict-aliasing`.
- Every intrinsic call is checked immediately with `ASSERTEQ_64`.
- A pass confirms the current LSX backend behavior for low/high float-to-int64 conversion and its rounding-mode variants.
