# Research: sources/gcc/gcc/config/i386/avx512vp2intersectvlintrin.h

## Purpose
Adds AVX-512 VP2INTERSECT intrinsics for 128-bit and 256-bit vectors, gated by AVX-512VL in addition to the base VP2INTERSECT feature.

## Important APIs/Data Structures
- `_mm_2intersect_epi32`, `_mm256_2intersect_epi32`
- `_mm_2intersect_epi64`, `_mm256_2intersect_epi64`
- Output masks carried through `__mmask8 *`
- Target gate: `avx512vp2intersect,avx512vl`

## Control Flow
The file enables the combined target when needed, then exposes four void inline wrappers. Each wrapper simply casts the public vector types to the internal vector type expected by the matching builtin and forwards the output-mask pointers unchanged.

## Dependencies
Depends on `<immintrin.h>`, AVX-512VL type definitions, and the i386 backend builtins for 128-bit and 256-bit VP2INTERSECT forms.

## Integration Points
This header is the narrow-vector companion to the 512-bit VP2INTERSECT header. Code using width-polymorphic wrappers relies on these names to mirror the 512-bit API shape.

## Risks
Mask outputs are still `__mmask8` even for 256-bit 32-bit lanes, which can surprise callers. Pointer-based results also make constexpr-style usage impossible and complicate generic abstractions.

## Test/Build Signals
The strongest signals are compile coverage for both widths plus assembly checks under `-mavx512vp2intersect -mavx512vl`. Negative tests should ensure the header is not directly included without `<immintrin.h>`.
