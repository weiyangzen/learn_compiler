# Research: sources/gcc/gcc/config/i386/avx512bitalgvlintrin.h

## Purpose
This header extends AVX-512 BITALG support to VL-sized vectors. It provides 128-bit and 256-bit popcount and bitshuffle-mask intrinsics so code using AVX-512VL can access BITALG functionality without full 512-bit registers.

## Important APIs/Data Structures
- The API surface mirrors the full-width BITALG header but adds narrower widths:
- `_mm256_popcnt_epi8`, `_mm256_popcnt_epi16`, `_mm_popcnt_epi8`, `_mm_popcnt_epi16`
- masked and zero-masked popcount forms for 128-bit and 256-bit vectors
- `_mm256_bitshuffle_epi64_mask`, `_mm_bitshuffle_epi64_mask`
- masked bitshuffle-mask variants for both widths
- The header uses `__m256i`, `__m128i`, `__mmask32`, `__mmask16`, and `__mmask8`.
- It also depends on AVX-512-flavored zero helpers such as `_mm256_avx512_setzero_si256()` and `_mm_avx512_setzero_si128()` supplied elsewhere in GCC’s intrinsic stack.

## Control Flow
The file is a direct set of wrappers. After ensuring `avx512bitalg` and `avx512vl` are enabled, each intrinsic forwards to the corresponding 128-bit or 256-bit builtin. Masked forms inject either a passthrough vector or an explicit zero vector. There is no library-side algorithmic processing beyond type casting and mask routing.

## Dependencies
- Requires both AVX-512 BITALG and AVX-512VL.
- Must sit inside the `<immintrin.h>` include stack to obtain vector and mask type definitions as well as zero helpers.
- Depends on backend builtins for `vpopcount*` and `vpshufbitqmb*` at 128-bit and 256-bit widths.

## Integration Points
This header is the narrower-width companion to `avx512bitalgintrin.h`. Together they provide a consistent BITALG API across register widths. The use of AVX-512-specific zero helpers also shows that it integrates closely with GCC’s AVX-512VL support headers rather than standing alone as a plain AVX2-style vector wrapper set.

## Risks
- The naming and semantics are mostly repetitive across widths, which raises copy/paste risk around builtin suffixes, mask sizes, and helper calls.
- The file depends on helper zero constructors defined elsewhere with AVX-512-specific names; if those helpers change, the `maskz` forms here could break even though the BITALG builtins remain correct.

## Test/Build Signals
- Build gating explicitly requires both feature macros and uses `#pragma GCC target("avx512bitalg,avx512vl")` when necessary.
- Narrow-width popcount and bitshuffle forms should be tested separately from the 512-bit header because they rely on different builtin entry points and different zero helpers.
