# Research: sources/gcc/gcc/config/i386/avxvnniint16intrin.h

## Purpose
Defines AVX-VNNI-INT16 intrinsics for 128-bit and 256-bit dot-product operations over packed 16-bit integer lanes, including signed/unsigned and saturating combinations.

## Important APIs/Data Structures
- `_mm_dpwsud_avx_epi32`, `_mm_dpwusds_avx_epi32`, `_mm_dpwuuds_avx_epi32`
- 256-bit counterparts with `_mm256_` prefixes
- `__m128i`, `__m256i`, internal `__v4si`/`__v8si`
- Target gate: `#pragma GCC target("avxvnniint16")`

## Control Flow
The header conditionally enables the target and then forwards each intrinsic to a dedicated builtin such as `__builtin_ia32_vpdpwsud128` or `__builtin_ia32_vpdpwuuds256`. The returned vector is always the updated 32-bit accumulator.

## Dependencies
Needs `<immintrin.h>`, AVX integer vector types, and backend support for the AVX-VNNI-INT16 builtin family.

## Integration Points
This file extends GCC's VNNI intrinsic surface for narrower AVX widths and for INT16-specific arithmetic forms. It integrates with code generators for ML inference kernels and packed integer math libraries.

## Risks
The mnemonic differences (`wsud`, `wusd`, `wuud`, plus saturating `s` suffixes) encode signedness and saturation semantics compactly; user mistakes are easy. There is also no mask or runtime-dispatch layer.

## Test/Build Signals
Compile tests should exercise all six arithmetic variants at both widths. Assembly checks should verify the expected VNNI-INT16 opcodes and preserve accumulator semantics.
