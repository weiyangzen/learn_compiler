# Research: sources/gcc/gcc/config/i386/avx512ifmavlintrin.h

## Purpose
This header brings AVX-512 IFMA operations down to the AVX-512VL 128-bit and 256-bit vector widths. It mirrors the 512-bit IFMA header but adds VL gating and a mix of macro and inline forms for smaller packed unsigned 64-bit vectors.

## Important APIs and Data Structures
- Uses `__m128i`, `__m256i`, and `__mmask8`.
- Unmasked `_mm_madd52{lo,hi}_epu64` and `_mm256_madd52{lo,hi}_epu64` are defined as macros that directly invoke the 128-bit or 256-bit IFMA builtins.
- Masked and mask-zero variants are inline wrappers for each width, targeting `__builtin_ia32_vpmadd52{l,h}uq128_*` and `__builtin_ia32_vpmadd52{l,h}uq256_*`.
- Builtin vector carrier types are `__v2di` for 128-bit and `__v4di` for 256-bit forms.

## Control Flow
- The header checks for both `__AVX512VL__` and `__AVX512IFMA__`; if either is missing, it pushes `#pragma GCC target("avx512ifma,avx512vl")`.
- Unmasked operations are macro-expanded immediately into builtin calls.
- Masked operations are one-line inline wrappers that pass through a merge vector or use the `_maskz` builtin to generate zeroed inactive lanes.

## Dependencies
- Depends on `<immintrin.h>` for vector and mask type definitions.
- Requires GCC builtin support for the 128-bit and 256-bit IFMA instructions.
- Relies on both AVX-512VL and AVX-512IFMA feature availability or the temporary target pragma fallback.

## Integration Points
- This file is the VL bridge that lets common 128-bit and 256-bit code use the same VPMADD52 instruction family without promoting everything to `__m512i`.
- It aligns with Intel intrinsic naming, so portable x86 crypto or multiprecision code can switch compilers with minimal source changes.
- Backend integration is entirely through the builtin calls; the header does not define any new behavior beyond naming and mask conventions.

## Risks
- The mixture of macros and inline functions means API behavior differs slightly by form, especially around argument type checking and constant-expression diagnostics.
- Using `__mmask8` for both 128-bit and 256-bit forms is correct for 64-bit lane counts, but it is an easy place for downstream misunderstanding.
- The header has no local semantic checks to distinguish low and high accumulation use cases, so misuse compiles cleanly.

## Test/Build Signals
- Direct include is rejected.
- The `avx512ifma,avx512vl` target push/pop sequence is the main compile-time feature signal.
- A useful build check is that all eight masked variants compile and lower against GCC's builtin inventory in both optimized and non-optimized modes, since the unmasked operations are macros rather than functions.
