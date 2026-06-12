# Research: sources/gcc/gcc/config/i386/avxvnniintrin.h

## Purpose
Implements the base AVX-VNNI intrinsic layer for 128-bit and 256-bit dot-product instructions over packed byte or word inputs, without requiring AVX-512 encodings.

## Important APIs/Data Structures
- `_mm256_dpbusd_avx_epi32`, `_mm_dpbusd_avx_epi32`
- `_mm256_dpbusds_avx_epi32`, `_mm_dpbusds_avx_epi32`
- `_mm256_dpwssd_avx_epi32`, `_mm_dpwssds_avx_epi32`
- `__m128i`, `__m256i`, `__builtin_ia32_vpdp*`

## Control Flow
The header temporarily enables `avxvnni` when needed and defines eight simple inline wrappers. Each wrapper casts the accumulator and sources to the internal vector form and forwards them to the corresponding builtin.

## Dependencies
Depends on `<immintrin.h>`, AVX vector types, and the backend builtin family for AVX-VNNI instructions.

## Integration Points
This is the non-AVX-512 entry point for VNNI-style dot products and complements the AVX-512 VNNI headers. It is used by code that wants VNNI arithmetic on 128-bit or 256-bit vectors without mask semantics.

## Risks
The macro name `__DISABLE_AVXVNNIVL__` is slightly misleading because the file targets AVX-VNNI rather than AVX-512VL. Functionally it still gates pragma cleanup, but naming drift could confuse maintainers.

## Test/Build Signals
Compile tests should cover all eight APIs under `-mavxvnni`. Assembly tests should distinguish byte-based versus word-based dot-product instructions and both saturating and non-saturating forms.
