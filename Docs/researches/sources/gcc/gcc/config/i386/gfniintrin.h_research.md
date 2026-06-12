# Research: sources/gcc/gcc/config/i386/gfniintrin.h

## Purpose
This header exposes the GFNI intrinsic API for carry-less finite-field byte operations and affine transforms across SSE, AVX, and AVX-512 widths. It wraps the public Intel intrinsics onto GCC builtins while handling multiple ISA combinations and mask forms.

## Important APIs/data structures
- Core operations: `_mm*_gf2p8mul_epi8`, `_mm*_gf2p8affine_epi64_epi8`, `_mm*_gf2p8affineinv_epi64_epi8`
- Width families: 128-bit, 256-bit, and 512-bit versions
- Masked APIs: `_mm_mask_*`, `_mm_maskz_*`, `_mm256_mask_*`, `_mm512_mask_*`
- Feature-state macros: `__DISABLE_GFNI__`, `__DISABLE_GFNIAVX__`, `__DISABLE_GFNIAVX512VL__`, `__DISABLE_GFNIAVX512VLBW__`, `__DISABLE_GFNIAVX512F__`, `__DISABLE_GFNIAVX512FBW__`

## Control flow
1. Requires inclusion through `<immintrin.h>`.
2. Enables progressively different target feature bundles (`gfni,sse2`, `gfni,avx`, `gfni,avx512vl`, `gfni,avx512vl,avx512bw`, `gfni,avx512f`, `gfni,avx512bw`) in separate sections.
3. For each ISA subset, defines inline wrappers for multiply and affine/affine-inverse operations.
4. Under `__OPTIMIZE__`, immediates are handled by inline functions; otherwise macro fallbacks preserve compile-time immediates.
5. Masked forms pass merge/zero vectors explicitly to builtin mask operands.
6. Each temporary target state is popped before the next feature block.

## Dependencies
- Depends on the SIMD type environment from `<immintrin.h>`.
- Uses many GFNI builtins such as `__builtin_ia32_vgf2p8mulb_*`, `__builtin_ia32_vgf2p8affineqb_*`, and `__builtin_ia32_vgf2p8affineinvqb_*`.
- Depends on AVX-512 zero-vector helpers like `_mm_avx512_setzero_si128`.

## Integration points
- Frontend intrinsic surface for GFNI-aware cryptographic and bit-manipulation code.
- Closely tied to backend builtin registration and to generated builtin type definitions for the mask and vector signatures.

## Risks
- Multiple target-feature blocks make maintenance error-prone; forgetting to pop options or mismatching the required feature set would cause surprising compile failures.
- Affine operations require immediate constants, so the macro/function split is critical.
- Mask semantics are subtle because merge and zeroing behavior is explicit in the builtin signatures.

## Test/build signals
- Good signals are compile/codegen tests for each width and mask form, including immediate validation in optimized and non-optimized builds.
- Because the file spans many ISA subsets, coverage gaps could leave one feature block stale while others still pass.
