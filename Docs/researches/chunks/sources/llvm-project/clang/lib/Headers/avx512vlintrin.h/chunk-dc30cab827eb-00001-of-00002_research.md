## `sources/llvm-project/clang/lib/Headers/avx512vlintrin.h`

Partial Clang builtin header implementing AVX-512VL intrinsic wrappers for 128-bit and 256-bit vector widths. It is guarded against direct inclusion and expects `<immintrin.h>` to provide base SIMD types, mask types, constants, and lower-level SSE/AVX/FMA intrinsics.

Purpose: expose AVX-512VL forms of integer, floating-point, mask, memory, shuffle, conversion, scatter, compress/expand, permute, rotate, shift, and ternary-logic intrinsics. Most wrappers adapt existing 128/256-bit SSE/AVX operations to AVX-512 mask semantics using Clang `__builtin_ia32_*` builtins and vector casts.

Important configuration:
- `__DEFAULT_FN_ATTRS128` / `__DEFAULT_FN_ATTRS256`: always-inline, nodebug, `__target__("avx512vl")`, and minimum vector width attributes.
- C++11 mode adds `constexpr` via `__DEFAULT_FN_ATTRS*_CONSTEXPR`.
- Local helper vector typedefs: `__v2hi`, `__v4qi`, `__v2qi`.

Important symbol patterns:
- Compare macros: `_mm_cmp*_epi32_mask`, `_mm256_cmp*_epu64_mask`, floating `_mm_cmp_ps_mask`, `_mm256_cmp_pd_mask`, etc. Convenience predicates expand to generic compare macros with `_MM_CMPINT_*`.
- Masked arithmetic/logical wrappers: `_mm*_mask[z]_add/sub/mul/and/or/xor/...` generally compute an unmasked operation then select merge or zero passthrough.
- Floating FMA wrappers: `_mm*_mask`, `_mask3`, and `_maskz` variants for `fmadd`, `fmsub`, `fnmadd`, `fnmsub`, `fmaddsub`, `fmsubadd`.
- Compress/expand and memory operations use dedicated builtins such as `__builtin_ia32_compress*`, `expand*`, `load*mask`, `store*mask`, plus unaligned packed alias structs for plain load/storeu.
- Conversion intrinsics cover signed/unsigned int-float/double conversions and truncating variants.
- Rotate/shift intrinsics use immediate macros (`prol*`, `pror*`) and variable rotate helpers using `__builtin_elementwise_fshl/fshr`.
- Permute/shuffle/test/ternary logic wrappers use either target builtins or selection over existing AVX/SSE intrinsics.

Dependencies and integration role:
- Depends on Clang x86 builtins, vector extension types (`__v4si`, `__v8sf`, etc.), SIMD public types (`__m128`, `__m256i`, `__mmask8`), and existing intrinsics from headers included before this file.
- Acts as Clang’s public compatibility layer for AVX-512VL intrinsics: user calls map directly to compiler builtins, which then lower to LLVM IR/instructions.
- Immediate-operand intrinsics are macros rather than functions where compile-time immediates are expected by the backend.

Risks and gotchas:
- Many macros evaluate arguments through casts and builtin calls; callers should avoid side-effect-heavy expressions.
- Some operations require specific immediate ranges or scale values, but this chunk does not show validation; diagnostics depend on builtin handling.
- Aligned load/store wrappers dereference typed vector pointers directly, so alignment and aliasing expectations matter.
- Mask widths are commonly `__mmask8` even for 2-lane or 4-lane operations; inactive upper mask bits are effectively irrelevant to the visible lane count.
- This is a partial file view; trailing shuffle definitions and later cleanup/undef sections are not visible here.

Study notes:
- The dominant implementation idiom is `result = select(mask, operation(args), passthrough_or_zero)`.
- `mask` variants merge with an explicit old value, `maskz` variants merge with zero, and `mask3` FMA/permutation variants use a different operand as passthrough.
- Integer lane width determines the select builtin: `selectd` for 32-bit lanes, `selectq` for 64-bit lanes, `selectps/pd` for floating lanes.
- This header is ABI/tooling-relevant because intrinsic names, signatures, target attributes, and builtin mappings define the source-level contract users compile against.
