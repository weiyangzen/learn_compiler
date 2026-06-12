# Research: sources/gcc/gcc/config/i386/avx512bwintrin.h

## Purpose
This header exposes GCC's AVX-512BW intrinsic surface through inline wrappers and macro fallbacks. It adapts byte and word oriented AVX-512 operations, mask-register utilities, unaligned loads/stores, narrowing/widening conversions, comparisons, permutations, saturating arithmetic, shuffle/align helpers, and masked execution forms to Intel-style intrinsic names while routing actual code generation through GCC builtins.

## Important APIs/Data Structures
- `__mmask64` is introduced here for 64-bit predicate masks; the file also uses existing `__mmask32` and `__mmask16` forms.
- Internal vector aliases such as `__v32hi`, `__v32hi_u`, `__v64qi`, and `__v64qi_u` back the byte and 16-bit word wrappers and support aliasing/unaligned access.
- Mask utility APIs cover test/or/arithmetic/conversion flows across 32-bit and 64-bit masks, including `_ktest_*`, `_kortest_*`, `_kadd_*`, `_knot_*`, `_kor_*`, `_kxor_*`, `_kand_*`, `_kandn_*`, `_cvtmask64_u64`, `_cvtu64_mask64`, `_load_mask64`, and `_store_mask64`.
- Vector movement and memory APIs include `_mm512_mask_mov_epi8`, `_mm512_mask_mov_epi16`, `_mm512_loadu_epi8`, `_mm512_loadu_epi16`, `_mm512_storeu_epi8`, and `_mm512_storeu_epi16`.
- Arithmetic and packing APIs span byte/word operations such as `_mm512_add_epi8`, `_mm512_subs_epu16`, `_mm512_avg_epu8`, `_mm512_mulhrs_epi16`, `_mm512_maddubs_epi16`, `_mm512_packs_epi16`, and `_mm512_packus_epi16`.
- Comparison and test APIs expose both fixed comparisons and predicate-parameterized forms, for example `_mm512_cmpeq_epi8_mask`, `_mm512_cmpgt_epu16_mask`, `_mm512_cmp_epi8_mask`, `_mm512_cmp_epu16_mask`, `_mm512_test_epi8_mask`, and `_mm512_testn_epi16_mask`.
- Late-file immediate-based helpers include `_mm512_alignr_epi8`, `_mm512_dbsad_epu8`, `_mm512_srli_epi16`, `_mm512_slli_epi16`, `_mm512_shufflehi_epi16`, `_mm512_shufflelo_epi16`, `_mm512_bslli_epi128`, and `_mm512_bsrli_epi128`.

## Control Flow
- The header first enforces inclusion through `<immintrin.h>` and rejects direct inclusion with `#error`.
- If `__AVX512BW__` is not already enabled, it temporarily pushes GCC target options, applies `#pragma GCC target("avx512bw")`, and marks the local state with `__DISABLE_AVX512BW__`.
- Most APIs are `extern __inline` wrappers marked `__gnu_inline__`, `__always_inline__`, and `__artificial__`. These wrappers cast user-facing vector types into internal vector aliases and call a single `__builtin_ia32_*` entry point.
- Unmasked entry points usually pass an all-ones predicate such as `(__mmask64)-1` or `(__mmask32)-1`; mask-zero forms feed `_mm512_setzero_si512()` as the passthrough operand; mask-merge forms pass the caller-provided merge value.
- Some helpers switch behavior under `__OPTIMIZE__`. In optimized builds they are inline functions; otherwise they become macros that preserve the same builtin call shape. The macro-heavy regions cover mask shifts and many immediate-operand helpers near the end of the file.
- The header ends by undoing the temporary target override with `#pragma GCC pop_options` when it introduced the override itself.

## Dependencies
- Depends on prior inclusion from `<immintrin.h>`, which must provide fundamental vector types such as `__m128i`, `__m256i`, `__m512i`, mask typedefs smaller than 64 bits, and helpers like `_mm512_setzero_si512()`, `_mm256_setzero_si256()`, and `_mm256_undefined_si256()`.
- Depends heavily on GCC x86 backend builtins named `__builtin_ia32_*`; this file is an API veneer rather than an implementation of the instructions.
- Uses GCC-specific attributes, vector extensions, target pragmas, and optimization conditionals, so it is coupled to GCC frontend/backend behavior rather than portable C.

## Integration Points
- Serves as the AVX-512BW specialization layer within the x86 intrinsic header stack. Code including `<immintrin.h>` gets these names when the compiler configuration exposes the header.
- Integrates with the compiler's builtin lowering path: every user-facing intrinsic name is translated into one builtin call with explicit casts, masks, merge operands, or zero vectors.
- Relies on existing AVX-512 base helpers for zero/undefined vectors, so it composes with previously-defined intrinsic families instead of standing alone.
- The macro fallback regions matter to callers that require compile-time immediates or build without optimization, because those forms avoid relying solely on inline-function constant propagation.

## Risks
- The file is large and repetitive, so maintenance risk is primarily signature drift: a wrong mask width, wrong passthrough vector type, or wrong signed/unsigned builtin would silently expose the wrong instruction semantics.
- Immediate-based wrappers multiply some arguments by 8 before passing them to byte-shift builtins, so misuse or inconsistent documentation around lane-vs-byte units would be easy to introduce.
- The mixture of inline functions and macro fallbacks means debugging and diagnostics can differ between optimized and non-optimized builds.
- Memory helpers use aliasing-friendly internal types with alignment 1 for unaligned access; that is intentional, but any change to those typedefs would affect correctness of load/store wrappers broadly.
- Because this header self-enables `avx512bw` when needed, code can compile successfully even if the surrounding translation unit was not globally built for that ISA, which is useful but can obscure where ISA requirements originate.

## Test/Build Signals
- Direct inclusion is a hard build failure due to the top-level `#error`.
- Feature gating is explicit: successful compilation of the wrappers requires GCC support for `#pragma GCC target("avx512bw")` and the referenced `__builtin_ia32_*` builtins.
- The split `__OPTIMIZE__` paths are a clear signal that both optimized and non-optimized compilation modes matter for this header and should be covered when validating behavior.
- The header contains no runtime tests, assertions, or comments describing validation strategy; the strongest in-file build signals are the target pragma, builtin names, and final `push_options`/`pop_options` symmetry.
