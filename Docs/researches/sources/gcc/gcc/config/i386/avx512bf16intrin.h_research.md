# Research: sources/gcc/gcc/config/i386/avx512bf16intrin.h

## Purpose
This header exposes the base AVX-512 BF16 intrinsic surface in GCC. It provides conversion helpers between BF16 and FP32 and the BF16 dot-product wrapper used by workloads such as matrix multiply and inference kernels.

## Important APIs/Data Structures
- The file defines BF16 vector plumbing locally:
- `typedef __bf16 __v32bf __attribute__ ((__vector_size__ (64)));`
- `typedef __bf16 __m512bh __attribute__ ((__vector_size__ (64), __may_alias__));`
- Public APIs fall into three clusters:
- scalar BF16-to-float conversion via `_mm_cvtsbh_ss`
- BF16 packing from FP32 using `_mm512_cvtne2ps_pbh`, `_mm512_cvtneps_pbh`, and their `mask` / `maskz` variants
- BF16 dot product accumulation via `_mm512_dpbf16_ps` and masked forms
- The file also provides BF16-to-FP32 expansion helpers, `_mm512_cvtpbh_ps` and its masked variants, implemented by sign-extending BF16 lanes to 32-bit integers and left-shifting the payload into FP32 bit positions before reinterpreting as `__m512`.

## Control Flow
The header is structurally simple:
1. Reject direct inclusion unless `<immintrin.h>` is already active.
2. Enable `avx512bf16` locally with push/pop pragmas when the current translation unit lacks `__AVX512BF16__`.
3. Lower each intrinsic directly to one builtin, except the BF16-to-FP32 expansion helpers, which compose existing AVX-512 integer conversion and shift intrinsics to synthesize the result.

That synthesized expansion path is the only nontrivial control flow in the file. It converts packed BF16 elements through integer widening and shifting rather than calling a dedicated builtin.

## Dependencies
- Depends on `<immintrin.h>` for surrounding type definitions and helper intrinsics.
- Depends on GCC support for `__bf16` and AVX-512 BF16 builtins such as `__builtin_ia32_cvtne2ps2bf16_*` and `__builtin_ia32_dpbf16ps_*`.
- Reuses AVX-512 integer helpers like `_mm512_cvtepi16_epi32`, `_mm512_slli_epi32`, and mask-aware variants for the BF16 expansion path.

## Integration Points
This file integrates the BF16 ISA subset into GCC’s x86 intrinsic stack. Higher-level numeric kernels can use its conversion and dot-product APIs while relying on surrounding AVX-512 headers for masks, vector types, and auxiliary integer transforms. The BF16 conversion helpers also form a dependency surface for narrower VL-specific BF16 headers that provide 128-bit and 256-bit analogues.

## Risks
- The BF16-to-FP32 expansion path depends on bit-level reinterpretation. Any change to widening or shifting helpers would affect semantic correctness even though no dedicated BF16 builtin is involved there.
- `__may_alias__` on `__m512bh` is necessary for Intel-compatible aliasing flexibility; changing or omitting it could create subtle aliasing bugs in user code.
- Mask widths vary between packed BF16 outputs (`__mmask32`) and FP32 accumulation outputs (`__mmask16`), so maintenance errors can easily wire the wrong mask type.

## Test/Build Signals
- Direct inclusion is rejected, and missing feature enablement is handled through `#pragma GCC target("avx512bf16")`.
- The presence of both builtin-backed wrappers and synthesized conversion logic suggests tests should cover codegen and semantic correctness, especially for `_mm512_cvtpbh_ps`.
- Successful compilation depends on frontend `__bf16` support and backend recognition of the BF16 builtins; either missing piece would break the header.
