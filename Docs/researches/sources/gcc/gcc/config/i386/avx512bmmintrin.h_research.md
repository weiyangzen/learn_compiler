# Research: sources/gcc/gcc/config/i386/avx512bmmintrin.h

## Purpose
This header introduces GCC intrinsic wrappers for the AVX-512 BMM subset. It exposes boolean matrix multiply accumulate operations and per-byte bit-reversal on 512-bit vectors.

## Important APIs/Data Structures
- The public API surface is small:
- `_mm512_bmacor16x16x16`
- `_mm512_bmacxor16x16x16`
- `_mm512_bitrev_epi8`
- `_mm512_mask_bitrev_epi8`
- `_mm512_maskz_bitrev_epi8`
- All APIs operate on `__m512i`, with mask control via `__mmask64` for the bit-reversal family.
- Lowering uses dedicated builtins `__builtin_ia32_vbmacor16x16x16_v32hi`, `__builtin_ia32_vbmacxor16x16x16_v32hi`, and `__builtin_ia32_vbitrevb512_mask`.

## Control Flow
The header uses the standard GCC intrinsic-wrapper pattern: include guard, temporary target enablement for `avx512bmm`, then one-call inline wrappers. The bit-reversal family differs slightly by choosing among passthrough, zero, or undefined vectors depending on whether the variant is `mask`, `maskz`, or unmasked.

## Dependencies
- Must be reached through `<immintrin.h>`.
- Depends on AVX-512 BMM builtin support in GCC’s x86 backend.
- Reuses generic AVX-512 zero and undefined constructors for the bit-reversal wrappers.

## Integration Points
This file adds the BMM ISA subset to GCC’s x86 intrinsic layer and serves as the full-width counterpart to the VL-specific `avx512bmmvlintrin.h`. Consumers implementing bit-oriented kernels can use it for boolean matrix accumulation and byte-level bit reversal while relying on neighboring intrinsic headers for common vector types and helpers.

## Risks
- The boolean matrix multiply builtins are specialized and uncommon, so they are at higher risk of receiving less test coverage than mainstream arithmetic intrinsics.
- The bit-reversal API mixes vector returns with mask-controlled passthrough semantics; a mistaken default vector in masked forms would alter inactive lanes silently.
- The file is new relative to older AVX-512 headers, so backend/frontend skew is a realistic risk during bring-up.

## Test/Build Signals
- The copyright range beginning in 2025 is a signal that this header is comparatively new in the tree.
- Build enablement is explicit through `#pragma GCC target("avx512bmm")`.
- The strongest validation targets are codegen tests that confirm the dedicated BMM builtins map to instructions and semantic tests that verify inactive-lane behavior in the `mask` and `maskz` bit-reversal forms.
