## `sources/llvm-project/clang/lib/Headers/avx2intrin.h`
Purpose: this header is Clang’s AVX2 public intrinsic surface for integer/vector operations. It must be included via `<immintrin.h>`, and it maps Intel-style intrinsic names onto Clang vector expressions and x86-specific builtins under `__target__("avx2")`.

Important symbols/configuration: `__DEFAULT_FN_ATTRS256` and `__DEFAULT_FN_ATTRS128` force always-inline, suppress debug info, require AVX2 codegen, and set minimum vector width. The file mixes `static __inline__` functions with macro wrappers for immediate-operand instructions such as `_mm256_alignr_epi8`, `_mm256_shuffle_epi32`, `_mm256_blend_epi16`, and the gather family. Visible intrinsic groups include arithmetic/saturating ops, compares, min/max, lane-local shuffles/unpacks, sign/zero extension converts, variable/fixed shifts, masked load/store, stream load, broadcasts, permutes, and AVX2 gather APIs.

Dependencies: it relies heavily on Clang builtins such as `__builtin_ia32_*`, `__builtin_elementwise_*`, `__builtin_convertvector`, and `__builtin_shufflevector`, plus vector typedefs and helper intrinsics defined elsewhere through `<immintrin.h>` (`__m128i`, `__m256i`, `__m256`, `__m256d`, `_mm256_setzero_*`, `_mm_undefined_*`, compare helpers used by gather wrappers). The code also depends on Clang’s internal vector element types like `__v32qi`, `__v16hi`, `__v8si`, `__v4di`.

Integration role: this is ABI-relevant compiler header glue. It defines the source-level contract that user code sees, while steering Clang toward either exact target builtins or generic vector IR patterns. Many wrappers preserve Intel lane semantics explicitly, especially 128-bit-lane-local shuffles/permutations inside 256-bit registers.

Risks: many intrinsics require literal immediates but are exposed as macros, so misuse may fail late or generate poor diagnostics. Several operations are lane-local despite 256-bit operands, which is easy to misunderstand. Signedness matters: the file contains explicit comments/workarounds where plain `char` vector types could be signed or unsigned. Memory-sensitive APIs have sharp edges: `_mm256_stream_load_si256` requires 32-byte alignment, gather scales must be 1/2/4/8, and masked loads/stores preserve or zero elements based on top bits of mask lanes. Because functions carry `__target__("avx2")`, including them in generic code can create feature-fragmented codegen.

Study notes: treat the header as a taxonomy of how Clang implements intrinsics: pure vector operators for simple ops, elementwise builtins for saturating/abs/min/max/popcount-like behavior, and `__builtin_ia32_*` for instructions with strict x86 semantics. Pay attention to comments describing per-lane behavior and to wrappers around gathers/masks, since those show how higher-level Intel APIs are assembled from lower-level Clang primitives.

## `sources/llvm-project/clang/lib/Headers/avx512bf16intrin.h`
Purpose: this header exposes AVX-512 BF16 intrinsics for bfloat16 conversion and dot-product operations. It is only reachable through `<immintrin.h>` and is additionally gated by `__SSE2__`.

Important symbols/configuration: it defines BF16 vector aliases `__v32bf` and `__m512bh`, plus deprecated alias `__bfloat16`. `__DEFAULT_FN_ATTRS512` and `__DEFAULT_FN_ATTRS` mark wrappers with `__target__("avx512bf16")`; constexpr variants are enabled in C++11+. The visible API centers on `_mm_cvtsbh_ss`, `_mm512_cvtne2ps_pbh`, `_mm512_cvtneps_pbh`, `_mm512_dpbf16_ps`, and `_mm512_cvtpbh_ps`, with mask and maskz variants for each conversion/compute family.

Dependencies: implementations use AVX-512 BF16-specific builtins such as `__builtin_ia32_cvtne2ps2bf16_512`, `__builtin_ia32_cvtneps2bf16_512_mask`, and `__builtin_ia32_dpbf16ps_512`, plus selection builtins like `__builtin_ia32_selectpbf_512` and `__builtin_ia32_selectps_512`. The header also assumes externally defined vector/types/helpers such as `__m256bh`, `__m512`, mask types, `_mm512_setzero_si512`, `_mm256_setzero_si256`, and `_mm512_setzero_ps`.

Integration role: this is the Clang front-end bridge for AVX-512 BF16 source APIs. It normalizes BF16 conversions and masked accumulation semantics into compiler builtins so user code can target BF16 instructions without writing inline assembly.

Risks: BF16 support is feature- and type-sensitive. `__bf16`/`__m256bh` must already exist via surrounding headers/toolchain support. Masked wrappers differ between merge and zero semantics, so using the wrong variant changes numerical behavior. The dot-product APIs accumulate into FP32 lanes, which is important for precision expectations. The `__SSE2__` outer guard means availability is not solely tied to `avx512bf16`.

Study notes: this file is much more structured than `avx2intrin.h`: one scalar conversion, packed narrowing conversions, BF16 dot product, then BF16-to-FP32 expansion. It is a good example of how Clang models newer ISA extensions mostly as thin wrappers over dedicated target builtins, with mask behavior factored through select builtins rather than custom control flow.

## `sources/llvm-project/clang/lib/Headers/avx512bitalgintrin.h`
Purpose: this header provides a small AVX-512 BITALG intrinsic surface, mainly vector popcount and bit-shuffle-mask operations. It is another `<immintrin.h>`-only public header.

Important symbols/configuration: the single `__DEFAULT_FN_ATTRS` macro sets `__target__("avx512bitalg")`, min vector width 512, and constexpr in C++11+. Exposed intrinsics are `_mm512_popcnt_epi16`, `_mm512_popcnt_epi8`, their mask/maskz forms, and `_mm512_bitshuffle_epi64_mask` / `_mm512_mask_bitshuffle_epi64_mask`.

Dependencies: popcount uses `__builtin_elementwise_popcount`; masked vector forms use `__builtin_ia32_selectw_512` and `__builtin_ia32_selectb_512`; bitshuffle mask uses `__builtin_ia32_vpshufbitqmb512_mask`. It also relies on externally defined AVX-512 types and helpers like `__m512i`, `__mmask32`, `__mmask64`, and `_mm512_setzero_si512`.

Integration role: compared with the larger AVX headers, this file is a narrowly scoped feature header that adds BITALG-specific operations on top of the common AVX-512 type system. It is effectively a thin name-and-mask-semantics adapter over a few compiler primitives.

Risks: mask widths differ by operation (`__mmask32` for 16-bit lanes, `__mmask64` for 8-bit lanes and bitshuffle results), so type mismatches are easy. `_mm512_bitshuffle_epi64_mask` returns a mask, not a data vector, which changes how downstream code must consume it. As with other target-marked headers, accidental use in non-BITALG compilation paths can create target-feature dependencies.

Study notes: this file is useful as a minimal example of Clang intrinsic-header style. It shows the two common implementation patterns clearly: direct lowering to an elementwise builtin for pure per-lane transforms, and explicit select-builtins for merge/zero masking semantics.
