## `sources/llvm-project/clang/lib/Headers/avx512vlvbmi2intrin.h`
- Purpose: exposes AVX-512 VBMI2 intrinsics for 128-bit and 256-bit vectors under `avx512vl,avx512vbmi2`, covering compress/expand, masked load/store variants, fixed-count funnel shifts (`shldi`/`shrdi`), and variable-count funnel shifts (`shldv`/`shrdv`).
- Important symbols/configuration: `__DEFAULT_FN_ATTRS128`/`256` attach `__target__`, `__always_inline__`, `__nodebug__`, and minimum vector width; C++11 builds add `constexpr` wrappers. The file is gated behind `__IMMINTRIN_H`, so it is intended as an internal leaf included via `<immintrin.h>`.
- Dependencies: relies heavily on Clang x86 builtins such as `__builtin_ia32_compress*`, `expand*`, `expandload*`, `compressstore*`, `vpshld*`, `vpshrd*`, `select*`, and `__builtin_elementwise_fshl`/`fshr`; also depends on vector typedefs like `__v8hi`, `__v32qi`, and zero constructors like `_mm_setzero_si128`.
- Integration role: this is a compiler-header ABI shim, mapping Intel intrinsic names to exact builtin calls and mask-selection patterns so user code can target VBMI2 instructions without handwritten builtins.
- Risks: immediate-count forms are macros, so arguments may be evaluated in macro context and the shift count is only cast to `int`, not range-validated here; masked forms rely on correct mask widths (`__mmask8`, `__mmask16`, `__mmask32`); `_mm*_shrdv_*` explicitly swaps `__A` and `__B` for `fshr`, which is easy to misread if comparing against `shldv`.
- Study notes: the file shows two implementation styles: direct builtin wrappers for stateful operations like compress/expand, and macro aliases plus `select*` masking for immediate shift forms. The `mask` variants preserve `S`/`A`, while `maskz` variants merge with zero vectors.

## `sources/llvm-project/clang/lib/Headers/avx512vlvnniintrin.h`
- Purpose: provides AVX-512 VNNI intrinsics for 128-bit and 256-bit vectors under `avx512vl,avx512vnni`, mainly dot-product accumulate instructions over byte and word lanes.
- Important symbols/configuration: `__DEFAULT_FN_ATTRS128`/`256` set the VL+VNNI target attributes. Core unmasked intrinsics are macros like `_mm256_dpbusd_epi32`, `_mm_dpwssd_epi32`; masked and zero-masked variants are inline functions layered on top.
- Dependencies: uses Clang builtins `__builtin_ia32_vpdpbusd*`, `vpdpbusds*`, `vpdpwssd*`, `vpdpwssds*` and mask merges through `__builtin_ia32_selectd_128/256`; depends on vector type casts such as `__v32qu`, `__v16hi`, `__v8si`.
- Integration role: bridges Intel VNNI instruction names to Clang builtins and documents instruction semantics inline, which matters for frontend parsing and codegen tests that expect exact intrinsic spelling and mask behavior.
- Risks: the signed/unsigned mix is subtle: `dpbusd` consumes unsigned bytes from `A` and signed bytes from `B`, while `dpwssd` consumes signed 16-bit lanes on both sides. Saturating variants (`*ds`) differ semantically from plain accumulate forms and can be confused in review.
- Study notes: the documentation comments are unusually rich and effectively define the lane grouping rules. Masked wrappers compute the full operation first, then merge with `__S` or zero, matching common AVX-512 header conventions.

## `sources/llvm-project/clang/lib/Headers/avx512vlvp2intersectintrin.h`
- Purpose: exposes 128-bit and 256-bit AVX-512 VL VP2INTERSECT intrinsics, which compute cross-vector equality indicators and write results into two mask outputs.
- Important symbols/configuration: `__DEFAULT_FN_ATTRS128`/`256` target `avx512vl,avx512vp2intersect`; the public entry points are `_mm256_2intersect_epi32`, `_mm256_2intersect_epi64`, `_mm_2intersect_epi32`, `_mm_2intersect_epi64`.
- Dependencies: each wrapper is a thin call to `__builtin_ia32_vp2intersect_d_*` or `_q_*`, passing vector operands and pointers to output masks. It also depends on `__mmask8*` storage for all VL forms shown here.
- Integration role: unlike typical value-returning intrinsics, these wrappers model instructions that materialize results through mask-register outputs, so the header defines the C ABI surface with pointer arguments rather than vector return types.
- Risks: callers must provide valid writable mask pointers; there is no null or aliasing protection in the wrapper. The comments say “even/odd pair of mask registers,” but at C level the interface is just two output pointers, so the hardware register pairing is abstracted away.
- Study notes: the 32-bit and 64-bit forms differ only in vector element interpretation and builtin name suffix (`d` vs `q`). This file is pure wrapper glue with no masking combinators or constexpr behavior.

## `sources/llvm-project/clang/lib/Headers/avx512vnniintrin.h`
- Purpose: provides full-width 512-bit AVX-512 VNNI intrinsics for dot-product accumulate operations over bytes and words.
- Important symbols/configuration: a single `__DEFAULT_FN_ATTRS` macro targets `avx512vnni` with `__min_vector_width__(512)`. Public APIs include `_mm512_dpbusd_epi32`, `_mm512_dpbusds_epi32`, `_mm512_dpwssd_epi32`, `_mm512_dpwssds_epi32`, plus `mask` and `maskz` variants.
- Dependencies: implemented via `__builtin_ia32_vpdpbusd512`, `vpdpbusds512`, `vpdpwssd512`, `vpdpwssds512`, with post-operation mask blending through `__builtin_ia32_selectd_512`. Uses `_mm512_setzero_si512` for zero-masked behavior.
- Integration role: this is the 512-bit counterpart to the VL VNNI header, providing the canonical intrinsic spellings used by frontend tests and user code when targeting non-VL AVX-512 VNNI.
- Risks: same semantic hazards as the VL header apply, especially byte signedness and saturation behavior. Since masked wrappers preserve `__S` in masked-off lanes, misuse can silently retain stale accumulator data.
- Study notes: compared with the VL version, this file is structurally simpler: no macro-only base intrinsics, no C++ `constexpr`, and only 512-bit `selectd_512` merges.

## `sources/llvm-project/clang/lib/Headers/avx512vp2intersectintrin.h`
- Purpose: defines 512-bit AVX-512 VP2INTERSECT intrinsics for 32-bit and 64-bit element comparisons that emit two mask results.
- Important symbols/configuration: `__DEFAULT_FN_ATTRS` targets `avx512vp2intersect` with 512-bit minimum width. Public APIs are `_mm512_2intersect_epi32` and `_mm512_2intersect_epi64`.
- Dependencies: wrappers directly invoke `__builtin_ia32_vp2intersect_d_512` or `_q_512`; output masks are passed by pointer as `__mmask16*` for dword form and `__mmask8*` for qword form.
- Integration role: complements the VL header by defining the full-width variant of the same instruction family. It is part of Clang’s intrinsic-header surface rather than a runtime library.
- Risks: the include guard error string references `<avx512vp2intersect.h>` rather than the actual filename suffix `intrin.h`, which is minor but noteworthy. As with the VL form, pointer outputs require correct storage and lifetime handling by callers.
- Study notes: the only real distinction from the VL file is mask size and vector width. The interface makes clear that intersection results are masks, not compressed vectors or counts.

## `sources/llvm-project/clang/lib/Headers/avx512vpopcntdqintrin.h`
- Purpose: exposes 512-bit AVX-512 VPOPCNTDQ intrinsics for per-lane population count over 64-bit and 32-bit elements.
- Important symbols/configuration: `__DEFAULT_FN_ATTRS` targets `avx512vpopcntdq`; in C++11 and later the inline functions become `constexpr`. Public functions are `_mm512_popcnt_epi64`, `_mm512_popcnt_epi32`, and corresponding `mask`/`maskz` variants.
- Dependencies: uses `__builtin_elementwise_popcount` for the core count and `__builtin_ia32_selectq_512` / `selectd_512` for masked merges. Zero-masked forms delegate to the masked form with `_mm512_setzero_si512()`.
- Integration role: this header maps a simple semantic operation to target-specific codegen, ensuring elementwise popcount can be expressed through standard intrinsic names while still requiring the AVX-512 VPOPCNTDQ feature.
- Risks: because the implementation uses elementwise popcount builtins, the semantic contract is lane-wise count, not scalar reduction; misuse by callers expecting horizontal totals is possible. Mask widths differ by element size (`__mmask8` for 64-bit lanes, `__mmask16` for 32-bit lanes).
- Study notes: this file is a good example of Clang using generic elementwise builtins where possible instead of x86-specific instruction builtins, then adding x86-specific merge semantics around them.

## `sources/llvm-project/clang/lib/Headers/avx512vpopcntdqvlintrin.h`
- Purpose: provides 128-bit and 256-bit VL forms of AVX-512 VPOPCNTDQ intrinsics for lane-wise popcount on 32-bit and 64-bit elements.
- Important symbols/configuration: `__DEFAULT_FN_ATTRS128`/`256` target `avx512vpopcntdq,avx512vl`, with optional `constexpr` in C++11+. APIs include `_mm_popcnt_epi64`, `_mm_popcnt_epi32`, `_mm256_popcnt_epi64`, `_mm256_popcnt_epi32`, plus masked forms.
- Dependencies: core computation again uses `__builtin_elementwise_popcount`, while masking uses `__builtin_ia32_selectq_128/256` and `selectd_128/256`; zero-masked wrappers reuse masked variants with `_mm_setzero_si128` or `_mm256_setzero_si256`.
- Integration role: extends the full-width VPOPCNTDQ interface down to VL sizes while keeping the same naming and merge conventions as the rest of the AVX-512 header family.
- Risks: mask widths are uniform by destination lane count, not by source integer bit width alone, so `_mm_mask_popcnt_epi32` still uses `__mmask8` for 128-bit vectors. That is correct but easy to confuse if reading only the element type.
- Study notes: the structure mirrors `avx512vpopcntdqintrin.h` closely, making it easy to diff 512-bit and VL support. The file has no raw x86 popcount builtin calls; all target specificity is in attributes and merge builtins.

## `sources/llvm-project/clang/lib/Headers/avxifmaintrin.h`
- Purpose: defines AVX IFMA intrinsics for 128-bit and 256-bit VEX-encoded `VPMADD52HUQ` / `VPMADD52LUQ`, used for 52-bit limb multiply-add operations common in big-integer arithmetic.
- Important symbols/configuration: `__DEFAULT_FN_ATTRS128`/`256` target `avxifma` and become `constexpr` in C++11+. There is compatibility macro remapping under `#if !defined(__AVX512IFMA__) && defined(__AVXIFMA__)` so generic `_mm*_madd52*` names resolve to AVX forms when only AVX IFMA is enabled. The comment “must vex-encoding” signals encoding-sensitive intent.
- Dependencies: wrappers call `__builtin_ia32_vpmadd52huq128/256` and `vpmadd52luq128/256` over `__v2di` / `__v4di`. No masked variants exist in this file.
- Integration role: this header provides the non-AVX-512 IFMA intrinsic surface and also acts as a name-compatibility layer between AVX IFMA and AVX512 IFMA feature sets.
- Risks: semantics only consume the low 52 bits of each 64-bit lane in multiplicands, so callers using full 64-bit values without preconditioning may get surprising results. The macro aliasing section can also change which function name resolves based on feature defines, which matters for tests or conditional compilation.
- Study notes: unlike many AVX-512 headers, this file is documentation-heavy and return-value-only. The “hi” and “lo” variants differ only in whether they add bits `[103:52]` or `[51:0]` of the intermediate 104-bit product into `__X`.
