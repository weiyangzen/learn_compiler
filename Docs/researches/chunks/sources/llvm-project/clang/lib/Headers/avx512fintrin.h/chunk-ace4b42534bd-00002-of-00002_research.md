## `sources/llvm-project/clang/lib/Headers/avx512fintrin.h`

Purpose: this chunk is a large middle-to-end portion of Clang’s AVX-512F intrinsic header. It exposes C/C++ inline functions and macros that map Intel AVX-512F intrinsic names to Clang/X86 builtins, vector casts, mask selects, scalar rounding builtins, gather/scatter builtins, and a few compiler-generic vector helpers such as `__builtin_shufflevector`, `__builtin_convertvector`, and `__builtin_reduce_*`.

Important symbols and groups:
- Scalar FP operations with rounding and masks: `_mm_scalef_ss`, `_mm_mask*_scalef_*`, `_mm_sqrt_round_*`, `_mm_mask*_sqrt_*`, `_mm_cmp*_mask`, scalar FMA variants such as `_mm_mask_fmadd_ss`, `_mm_mask3_fnmsub_sd`.
- 512-bit lane shuffles, inserts, extracts, broadcasts, permutes: `_mm512_shuffle_*`, `_mm512_insert*`, `_mm512_extract*`, `_mm512_broadcast_*`, `_mm512_permutex*`, `_mm512_permutexvar_*`.
- Narrowing conversions and masked stores: signed saturation `_mm512_cvtsepi*`, unsigned saturation `_mm512_cvtusepi*`, truncating `_mm512_cvtepi*`, plus `*_storeu_*` forms.
- Gather/scatter wrappers: `_mm512_i64gather_*`, `_mm512_i32gather_*`, `_mm512_i64scatter_*`, `_mm512_i32scatter_*`, and legacy-looking low-half aliases such as `_mm512_i32logather_pd`.
- Mask-register operations: `_mm512_kand`, `_mm512_kandn`, `_mm512_kor`, `_mm512_kxor`, `_mm512_kxnor`, `_mm512_kortest*`, `_kshiftli_mask16`, `_cvtmask16_u32`, `_cvtu32_mask16`, `_load_mask16`, `_store_mask16`.
- Streaming memory operations: `_mm512_stream_si512`, `_mm512_stream_load_si512`, `_mm512_stream_pd`, `_mm512_stream_ps`, using aligned vector typedefs and non-temporal load/store builtins.
- Compress/expand operations: `_mm512_mask_compress_*`, `_mm512_maskz_compress_*`, `*_compressstoreu_*`, `_mm512_mask_expand*`, `_mm512_maskz_expand*`, `*_expandloadu_*`.
- Constructors and aliases: `_mm512_set_epi8/16/32/64`, `_mm512_setr_*`, `_mm512_set_ps/pd`, `_mm512_mask_set1_epi32/64`, conversion-name aliases like `_mm_cvtss_i32`.
- Reductions: `_mm512_reduce_{add,mul,and,or,min,max}_epi{32,64}`, unsigned variants, FP add/mul/min/max reductions, and masked forms.

Dependencies visible in the chunk:
- Relies on AVX vector typedefs and mask types defined elsewhere in the header stack: `__m512`, `__m512d`, `__m512i`, `__m256`, `__m256i`, `__m128`, `__m128d`, `__m128i`, `__mmask8`, `__mmask16`, and internal vector types like `__v16sf`, `__v8df`, `__v16si`, `__v8di`.
- Depends heavily on Clang target builtins named `__builtin_ia32_*`; these form the ABI/toolchain contract between the public intrinsic spelling and LLVM X86 lowering.
- Uses previously defined helper intrinsics such as `_mm512_setzero_*`, `_mm512_undefined_*`, `_mm_setzero_*`, `_mm256_setzero_si256`, `_mm512_and_epi32`, `_mm512_mask_mov_epi32`, and compare intrinsics.
- Uses target attribute macros `__DEFAULT_FN_ATTRS512`, `__DEFAULT_FN_ATTRS128`, `__DEFAULT_FN_ATTRS`, and `*_CONSTEXPR`, which are undefined at the end of the header.

Integration role: this header is the public compatibility layer for AVX-512F intrinsics in Clang. User code includes `<immintrin.h>` or `<x86intrin.h>`, calls Intel-style intrinsic names, and this file type-checks/casts arguments into the exact vector builtin signatures expected by Clang. The mask variants mostly compose an operation with `__builtin_ia32_select{ps,pd,d,q}_512`, while maskz variants select zero vectors. Macros are used where immediates or rounding controls must remain compile-time visible to builtins.

Risks and sharp edges:
- Many macros evaluate arguments inside casts and nested intrinsic calls; callers should avoid side effects in macro arguments.
- Immediate operands such as shuffle controls, rounding controls, and gather/scatter scales are only cast to `int` here; validity is enforced by builtin semantics or diagnostics elsewhere.
- Pointer-based gather/scatter/store intrinsics cast `void *` or `void const *` to vector pointer types. Correct element size, scale, alignment requirements, and address validity remain the caller’s responsibility.
- Streaming load/store explicitly uses 64-byte aligned vector typedefs; misuse with unaligned memory can be ABI or runtime-sensitive.
- Reduction comments document unspecified FP behavior for operation order, NaNs, and `-0.0`; these are not deterministic scalar reductions.
- Masked reductions inject neutral values into inactive lanes. That is correct for normal identities but has edge behavior worth studying for all-zero masks, signed min/max sentinels, unsigned max/min, infinities, and NaNs.
- Some scalar helpers mutate lane 0 by indexing vector values directly, e.g. `_mm_cvtu32_sd`, `_mm_cvtu64_ss`; this relies on Clang vector extension semantics.
- This chunk ends with macro cleanup and the include guard close, so any later code cannot depend on the `__DEFAULT_FN_ATTRS*` macro names remaining defined.

Study notes:
- The repeated pattern is: cast public vector type to internal vector type, call `__builtin_ia32_*`, cast back to public type. Understanding that pattern makes most entries mechanical.
- Masked intrinsics follow two conventions: merge-masked forms preserve a passthrough operand `W`/`O`, while maskz forms use a zero vector passthrough.
- For ABI/binary-tooling work, the important mapping is not the inline function body itself but the builtin selected, since LLVM lowers those builtins to target instructions or IR intrinsics.
- The low-half gather/scatter aliases are wrappers over the main i32 gather/scatter forms after `_mm512_castsi512_si256(vindex)`, so they intentionally consume only the lower 256 bits of a 512-bit index vector.
- The final `#undef` block confirms this file is intended to avoid leaking target-attribute helper macros into later headers or user code.
