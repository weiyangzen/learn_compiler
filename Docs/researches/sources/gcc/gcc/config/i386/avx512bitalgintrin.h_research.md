# Research: sources/gcc/gcc/config/i386/avx512bitalgintrin.h

## Purpose
This header exposes the base AVX-512 BITALG intrinsic surface in GCC. It covers vector popcount operations on 8-bit and 16-bit lanes and the bit-shuffle-to-mask instruction family on 512-bit vectors.

## Important APIs/Data Structures
- Public APIs are compact and focused:
- `_mm512_popcnt_epi8`, `_mm512_popcnt_epi16`
- masked and zero-masked popcount variants for both element widths
- `_mm512_bitshuffle_epi64_mask`
- `_mm512_mask_bitshuffle_epi64_mask`
- The file relies on `__m512i`, `__mmask64`, and `__mmask32`, all provided by the surrounding intrinsic headers.
- Every API lowers directly to one builtin, mainly `__builtin_ia32_vpopcountb_*`, `__builtin_ia32_vpopcountw_*`, and `__builtin_ia32_vpshufbitqmb512_mask`.

## Control Flow
The control flow is linear and uniform. After include and feature guards, each intrinsic casts the public vector type to the builtin’s internal vector type, provides passthrough or zero vectors for masked variants, and returns the builtin result cast back to the public type. There is no custom algorithmic logic beyond mask selection.

## Dependencies
- Must be included through `<immintrin.h>`.
- Depends on AVX-512 BITALG backend builtin support.
- Reuses general AVX-512 zero-vector helpers such as `_mm512_setzero_si512` for `maskz` behavior.

## Integration Points
This file plugs the BITALG instruction subset into GCC’s intrinsic API layer. It complements other AVX-512 bit-manipulation headers by providing full-width popcount and bit-shuffle mask generation, and its VL companion header supplies the narrower-width variants.

## Risks
- Mask/result widths differ between byte and word popcount operations, which makes maintenance mistakes around `__mmask64` versus `__mmask32` plausible.
- The bitshuffle APIs return masks rather than vectors, so callers and maintainers have to preserve that distinction; accidental vector-return rewrites would be semantically wrong while still looking superficially similar to neighboring intrinsics.

## Test/Build Signals
- The file self-enables `avx512bitalg` when necessary via target pragmas.
- Because every wrapper is a thin builtin façade, build validation should focus on correct builtin wiring, mask widths, and generated instruction selection rather than on library-side control flow.
