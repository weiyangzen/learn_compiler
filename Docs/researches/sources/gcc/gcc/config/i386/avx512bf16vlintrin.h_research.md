# Research: sources/gcc/gcc/config/i386/avx512bf16vlintrin.h

## Purpose
This header extends GCC’s BF16 intrinsic support to AVX-512 VL widths. It offers 128-bit and 256-bit BF16 conversion and dot-product APIs so code can use BF16 operations without requiring full 512-bit vector width.

## Important APIs/Data Structures
- Local BF16 vector typedefs establish the narrower shapes:
- `__v16bf`, `__v8bf`
- `__m256bh`, `__m128bh`
- alias `__bfloat16`
- Helper wrappers like `_mm_avx512_castsi128_ps`, `_mm256_avx512_castsi256_ps`, `_mm_avx512_slli_epi32`, `_mm256_avx512_slli_epi32`, `_mm_avx512_cvtepi16_epi32`, and `_mm256_avx512_cvtepi16_epi32` exist to build BF16 expansion logic on narrower lanes.
- Main API families:
- BF16 packing from FP32: `_mm256_cvtne2ps_pbh`, `_mm_cvtne2ps_pbh`, `_mm256_cvtneps_pbh`, `_mm_cvtneps_pbh`, with masked forms
- BF16 dot product accumulation: `_mm256_dpbf16_ps`, `_mm_dpbf16_ps`, and masked variants
- scalar float-to-BF16 narrowing via `_mm_cvtness_sbh`
- BF16-to-FP32 expansion: `_mm_cvtpbh_ps`, `_mm256_cvtpbh_ps`, plus masked variants

## Control Flow
The file mirrors the structure of the 512-bit BF16 header but adapts it to VL widths. After include and feature guards, most intrinsics lower directly to `__builtin_ia32_*` BF16 builtins. The BF16-to-FP32 expansion helpers are again synthesized by widening 16-bit lanes to 32-bit integers, shifting left by 16 bits, and reinterpreting the result as floating-point vectors. `_mm_cvtness_sbh` is a small special case: it constructs a temporary 4-lane FP32 vector, invokes a narrowing builtin with an undefined passthrough, and extracts the first BF16 lane.

## Dependencies
- Requires both `__AVX512BF16__` and `__AVX512VL__`, or temporarily enables them with `#pragma GCC target("avx512bf16,avx512vl")`.
- Depends on `<immintrin.h>` for core vector types, masks, undefined-value helpers, zero-value helpers, and mask-aware integer utilities.
- Uses GCC BF16 builtins and existing AVX-512 integer helper intrinsics to synthesize expansion paths.

## Integration Points
This header bridges full-width BF16 support and narrower vector code paths. It allows libraries that dispatch by vector width to share BF16 semantics across 128-, 256-, and 512-bit implementations. It also exposes helper routines that later headers or user code can reuse for BF16 bit reinterpretation on VL-sized vectors.

## Risks
- The file recreates some helper functionality locally under AVX-512-flavored names, which increases the chance of drift from canonical helpers elsewhere in the intrinsic stack.
- `_mm_cvtness_sbh` depends on constructing an intermediate vector and extracting lane zero; mistakes there would only affect the scalar helper and might escape broad vector-oriented tests.
- As in the 512-bit header, the conversion-expansion routines are bit-level compositions rather than direct builtins, so regressions can come from helper intrinsics rather than BF16-specific code.

## Test/Build Signals
- Build gating is explicit and conjunctive: both `avx512bf16` and `avx512vl` are required.
- The file contains both macro and inline-function entry points, so tests should verify compile behavior in contexts where constant immediates and lane widths matter.
- `_mm_cvtness_sbh`, `_mm_cvtpbh_ps`, and `_mm256_cvtpbh_ps` are the strongest semantic test targets because they are composed rather than simply forwarded.
