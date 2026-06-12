# Chunk Research: chunk_0fc27c273eab_0001

Source: `sources/gcc/gcc/config/i386/avx512fintrin.h`  
Line range: 1-8187

## Scope

This chunk is the opening 8,187 lines of GCC's AVX-512F intrinsic header for x86. It establishes the include guard, conditionally enables the `avx512f` target for the body of the header, declares the AVX-512 mask typedefs and mantissa-control enums, and then exposes a large set of `extern __inline` and macro implementations for AVX-512F intrinsics.

The chunk covers:

- 128-bit scalar `ss`/`sd` AVX-512F variants for arithmetic, rounding, conversion, comparison, mask, move/load/store, fixup, getexp/getmant, roundscale, scalef, min/max, and fused multiply-add families.
- 512-bit vector setup, casting-like construction helpers, integer arithmetic, shifts, ternary logic, floating arithmetic, floating FMA families, abs, broadcast, shuffle, rotate, and the beginning of packed floating-to-integer conversion wrappers.
- Multiple `#ifdef __OPTIMIZE__` regions where inline functions are used under optimization and macro fallbacks are used otherwise, primarily so immediate operands remain acceptable to GCC builtins.
- `#ifdef __x86_64__` regions for 64-bit scalar conversion APIs.

The range ends at line 8187 inside an unfinished declaration for `_mm512_mask_cvtt_roundps_epu32`; the rest of that conversion family is in the next chunk.

## Public API Surface

### Header Gating And Core Types

Lines 24-35 enforce inclusion through `<immintrin.h>`, define `_AVX512FINTRIN_H_INCLUDED`, and use `#pragma GCC push_options` plus `#pragma GCC target("avx512f")` when `__AVX512F__` is not already enabled. The marker `__DISABLE_AVX512F__` is set for the later `pop_options`, which is outside this chunk.

Lines 37-39 define the public mask scalar aliases:

- `__mmask8` as `unsigned char`
- `__mmask16` as `unsigned short`
- `__mmask32` as `unsigned int`

Lines 42-55 define `_MM_MANTISSA_NORM_ENUM` and `_MM_MANTISSA_SIGN_ENUM`, used by getmant intrinsics to form immediate operands by combining sign control and normalization mode.

### Local AVX-512 Compatibility Helpers

Lines 63-92 define `_mm_avx512_undefined_ps`, `_mm_avx512_undefined_pd`, `_mm_avx512_setzero_ps`, and `_mm_avx512_setzero_pd`. These mirror older SSE/AVX helpers but are local to the AVX-512 target context to avoid target-option mismatch when AVX-512 intrinsics call 128-bit helpers.

The undefined helpers intentionally return an uninitialized vector after suppressing `-Winit-self`; they are used as pass-through/undefined inactive-lane values for operations where a masked-off lane is not observable.

### 128-bit Scalar Floating Families

Lines 95-3804 define a dense set of scalar single/double wrappers:

- Rounded arithmetic: `_mm_{add,sub,mul,div,sqrt,scalef,min,max}_round_{ss,sd}` and mask/maskz forms.
- Non-rounded/current-rounding aliases: `_mm_mask_*_{ss,sd}`, `_mm_maskz_*_{ss,sd}`, and current-direction macros using `_MM_FROUND_CUR_DIRECTION`.
- Reciprocal estimates: `_mm_rcp14_{ss,sd}`, `_mm_rsqrt14_{ss,sd}`, and mask/maskz forms.
- Scalar conversion families between unsigned/signed integers and scalar `ss`/`sd`, including `u32`, `i32`, `si32`, and x86-64-only `u64`, `i64`, `si64` variants.
- Masked scalar load/store/move: `_mm_mask_load_{ss,sd}`, `_mm_maskz_load_{ss,sd}`, `_mm_mask_move_{ss,sd}`, `_mm_maskz_move_{ss,sd}`, `_mm_mask_store_{ss,sd}`.
- Fixup/get exponent/get mantissa/roundscale: `_mm_fixupimm*`, `_mm_getexp*`, `_mm_getmant*`, `_mm_roundscale*`, with explicit rounding and current-direction variants.
- Comparisons returning masks: `_mm_cmp_round_{ss,sd}_mask`, `_mm_mask_cmp_round_{ss,sd}_mask`, `_mm_cmp_{ss,sd}_mask`, `_mm_mask_cmp_{ss,sd}_mask`, plus scalar ordered compare `_mm_comi_round_{ss,sd}`.
- FMA scalar families: `_mm_fmadd*`, `_mm_fmsub*`, `_mm_fnmadd*`, `_mm_fnmsub*`, with mask, mask3, maskz, rounded, and current-direction forms.

Most wrappers are direct one-statement adapters around `__builtin_ia32_*`, with casts between public intrinsic vector types (`__m128`, `__m128d`, `__m128i`) and GCC internal vector modes (`__v4sf`, `__v2df`, `__v4si`, `__v2di`). Masked forms pass a merge vector `__W`; maskz forms pass a zero vector from `_mm_avx512_setzero_ps` or `_mm_avx512_setzero_pd`.

### Mask Register APIs

Lines 1726-1909 define AVX-512 mask manipulation operations for 16-bit masks:

- `_kshiftli_mask16`, `_kshiftri_mask16`
- `_kortest_mask16_u8`, `_kortestz_mask16_u8`, `_kortestc_mask16_u8`
- `_cvtmask16_u32`, `_cvtu32_mask16`
- `_load_mask16`, `_store_mask16`
- `_kand_mask16`, `_kandn_mask16`, `_kor_mask16`, `_kxnor_mask16`, `_kxor_mask16`, `_knot_mask16`
- `_kunpackb_mask16`

These map to `k*hi`/`kmovw` builtins and expose mask-register semantics in C. `_kortest_mask16_u8` is the only function in this group that writes through an output pointer: it stores the carry-flag result to `*__CF` and returns the zero-flag result.

### 512-bit Construction And Undefined/Zero Helpers

Lines 3806-4078 define the public 512-bit value constructors and undefined helpers:

- `_mm512_setzero_{ps,pd,si512}` and `_mm512_undefined_{ps,pd,epi32}` plus aliases `_mm512_undefined` and `_mm512_undefined_si512`.
- `_mm512_set_{ps,pd,epi32,epi64}` and reverse-order macros `_mm512_setr_{ps,pd,epi32,epi64}`.
- 4-lane repeat constructors `_mm512_set4_*` and reverse macros `_mm512_setr4_*`.

The constructors use vector compound literals or nested calls to set values in the expected Intel intrinsic order. Undefined helpers again use intentional self-initialization to provide an unspecified merge operand.

### 512-bit Floating Arithmetic

Lines 4079-7166 define the bulk of packed 512-bit AVX-512F arithmetic:

- Floating add/sub/mul/div/sqrt/min/max/scalef for `ps` and `pd`, including plain, masked, maskz, rounded, and current-direction variants.
- Packed reciprocal estimates `_mm512_rcp14_{ps,pd}` and reciprocal-square-root estimates `_mm512_rsqrt14_{ps,pd}`.
- Full packed FMA families: `fmadd`, `fmsub`, `fmaddsub`, `fmsubadd`, `fnmadd`, and `fnmsub` for `ps` and `pd`, with mask, mask3, maskz, and explicit-rounding variants.

The plain arithmetic wrappers generally call masked builtins with mask `-1` and an undefined merge vector. Masked forms merge with the caller-provided old value. Maskz forms pass `_mm512_setzero_si512`, `_mm512_setzero_ps`, or `_mm512_setzero_pd` depending on the builtin operand mode.

### 512-bit Integer Arithmetic, Shifts, Logic, Broadcasts, Shuffles, Rotates

The 512-bit integer/vector portion in this chunk includes:

- Add/sub for 32-bit and 64-bit lanes, with plain forms implemented as GCC vector `+`/`-` and masked forms using `padd*512_mask` / `psub*512_mask` builtins.
- Signed/unsigned 32x32-to-64 multiply variants `_mm512_mul_epi32` and `_mm512_mul_epu32` plus mask/maskz forms.
- Variable and immediate shifts for 32-bit and 64-bit lanes: `sll`, `srl`, `sra`, `sllv`, `srlv`, `srav`, and immediate `slli`, `srli`, `srai`, with mask/maskz forms.
- Ternary logic `_mm512_ternarylogic_epi{32,64}` and mask/maskz forms, where the immediate selects the truth table.
- Absolute value `_mm512_abs_epi{32,64}` with mask/maskz forms.
- Broadcasts from 128-bit and 256-bit sources: `broadcastss_ps`, `broadcastsd_pd`, `broadcastd_epi32`, `broadcastq_epi64`, `broadcast_f32x4`, `broadcast_i32x4`, `broadcast_f64x4`, and `broadcast_i64x4`, plus scalar set1 wrappers for 32-bit and 64-bit integers.
- Shuffles/permutations: `_mm512_shuffle_epi32`, `_mm512_shuffle_i64x2`, `_mm512_shuffle_i32x4`, `_mm512_shuffle_f64x2`, `_mm512_shuffle_f32x4`, and mask/maskz forms.
- Rotates by per-lane counts: `_mm512_rolv_epi{32,64}` and `_mm512_rorv_epi{32,64}`, plus mask/maskz forms.

Immediate-operand APIs are usually guarded by `__OPTIMIZE__`: under optimization they are inline functions taking `const int` or enum parameters; without optimization they are macros that preserve compile-time immediates for the builtin.

### Start Of 512-bit Conversion Families

Lines 7986-8187 begin packed floating-to-integer conversion wrappers:

- Complete in this chunk: `_mm512_cvtt_roundpd_epi32`, `_mm512_mask_cvtt_roundpd_epi32`, `_mm512_maskz_cvtt_roundpd_epi32`, `_mm512_cvtt_roundpd_epu32`, `_mm512_mask_cvtt_roundpd_epu32`, `_mm512_maskz_cvtt_roundpd_epu32`.
- Complete in this chunk: `_mm512_cvt_roundpd_epi32`, `_mm512_mask_cvt_roundpd_epi32`, `_mm512_maskz_cvt_roundpd_epi32`, `_mm512_cvt_roundpd_epu32`, `_mm512_mask_cvt_roundpd_epu32`, `_mm512_maskz_cvt_roundpd_epu32`.
- Started but incomplete at the chunk boundary: `_mm512_cvtt_roundps_epi32`, `_mm512_mask_cvtt_roundps_epi32`, `_mm512_maskz_cvtt_roundps_epi32`, `_mm512_cvtt_roundps_epu32`, and the declaration line for `_mm512_mask_cvtt_roundps_epu32`.

These conversions use `__m256i` outputs for 8 packed double lanes converted to 32-bit integer lanes and `__m512i` outputs for 16 packed single lanes converted to 32-bit integer lanes.

## Control Flow And Preprocessor Structure

There is no runtime branching in this chunk except for the implicit semantics of target instructions selected by GCC builtins. Control flow is almost entirely compile-time:

- Include protection rejects direct inclusion unless `_IMMINTRIN_H_INCLUDED` is defined.
- `#if !defined(__AVX512F__)` temporarily enables `avx512f` target options and defines `__DISABLE_AVX512F__`; the matching cleanup is outside this chunk.
- `#ifdef __OPTIMIZE__` selects inline functions for optimized builds and macros for non-optimized builds where immediates must be preserved for builtin constraints.
- `#ifdef __x86_64__` exposes 64-bit integer conversion intrinsics only on 64-bit targets.
- Plain current-rounding APIs either call explicit-rounding wrappers with `_MM_FROUND_CUR_DIRECTION` or directly pass `_MM_FROUND_CUR_DIRECTION` into the builtin.

Within individual wrappers, the control-flow pattern is fixed:

- Cast public vector inputs to internal vector modes.
- Supply merge operand: caller's `__W`, a zero vector for maskz, or an undefined vector for unmasked all-lane operations.
- Supply mask: caller's mask or `-1` for all lanes.
- Supply rounding/immediate argument when required.
- Return the builtin result cast back to the public intrinsic type.

## State And Side Effects

The header mostly has no persistent runtime state. Visible state interactions are:

- Preprocessor state: `_AVX512FINTRIN_H_INCLUDED`, `__DISABLE_AVX512F__`, and conditional exposure of APIs by `__OPTIMIZE__` and `__x86_64__`.
- Target-option state: `#pragma GCC push_options` changes target options for this header body when AVX-512F is not already active; `pop_options` is expected later in the file.
- Memory side effects:
  - `_mm_mask_store_ss` and `_mm_mask_store_sd` write through `float *` or `double *`.
  - `_load_mask16` reads a `__mmask16 *`.
  - `_store_mask16` writes a `__mmask16 *`.
  - `_kortest_mask16_u8` writes the carry-test result to an `unsigned char *`.
- Floating-point status and exception behavior is delegated to target instructions and builtin semantics. Rounding controls are passed through as immediate operands or `_MM_FROUND_CUR_DIRECTION`.

## Dependencies

This chunk depends on definitions supplied before or through `<immintrin.h>`:

- Public vector types: `__m128`, `__m128d`, `__m128i`, `__m256`, `__m256d`, `__m256i`, `__m512`, `__m512d`, `__m512i`.
- GCC internal vector modes: `__v4sf`, `__v2df`, `__v4si`, `__v2di`, `__v16sf`, `__v8df`, `__v16si`, `__v8di`, `__v16su`, `__v8du`, and related modes.
- Constants and enums from other intrinsic headers: `_MM_FROUND_CUR_DIRECTION`, `_MM_PERM_ENUM`.
- Helper intrinsics that may be declared in prior headers or later in this file: `_mm256_undefined_si256`, `_mm256_setzero_si256`, `_mm512_setzero_si512`, `_mm512_undefined_epi32`, `_mm512_undefined_pd`, and related 512-bit helpers.
- GCC x86 backend builtins, especially `__builtin_ia32_*` forms for AVX-512F mask, arithmetic, conversion, k-register, permutation, and FMA instructions.

## Risks And Maintenance Notes

- Immediate operands are fragile. Many builtins require compile-time constants; the `__OPTIMIZE__` function-vs-macro split is part of preserving that behavior. Refactoring macros into ordinary functions can break non-optimized builds or diagnostics.
- Mask type widths must match lane counts. This chunk mixes `__mmask8` for 8 double/64-bit lanes and scalar operations, `__mmask16` for 16 float/32-bit lanes, and `__mmask32` only in typedef setup. A wrong mask cast changes lane enable behavior.
- Merge operand choice is semantically important. Masked forms preserve `__W`, maskz forms zero masked-off lanes, and unmasked forms often pass undefined vectors with all-lane masks. Replacing undefined with zero can affect code generation; replacing zero with undefined breaks maskz semantics.
- Some wrappers implement subtract/negative FMA variants by negating vector operands and calling an `fmadd` builtin, while mask3 variants sometimes use distinct `vfmsub*` builtins. These sign transformations must be checked carefully if changing operand order.
- Scalar wrappers often have non-obvious operand order because x86 scalar operations preserve upper lanes from one operand while operating on the low lane of another. The builtin call order is the authoritative behavior.
- The local `_mm_avx512_*` helpers exist to avoid target-option mismatches. Replacing them with older `_mm_*` helpers may reintroduce attribute/target mismatch errors.
- This chunk includes a likely typo-level concern in `_mm_maskz_rcp14_sd`: it casts `_mm_avx512_setzero_ps()` to `__v2df` for a double result. This may be intentional due to vector-size equivalence, but it is worth cross-checking with generated tests or upstream history before modifying.
- The chunk boundary cuts through an active `#ifdef __OPTIMIZE__` conversion block. Any merged report must join the continuation before assessing that family as complete.

## Unresolved Cross-Chunk References

- The matching cleanup for `__DISABLE_AVX512F__` and `_AVX512FINTRIN_H_INCLUDED` is outside this chunk near the end of the file.
- The declaration beginning at line 8187, `_mm512_mask_cvtt_roundps_epu32`, is incomplete in this chunk; its parameters, body, macro fallback, and related conversion functions continue in the next chunk.
- Later chunks likely complete the packed conversion surface for `ps` to signed/unsigned integers, non-rounding aliases, further floating/integer conversions, comparisons, casts, reductions, and final mask/cast helpers.
- Several helpers used here are defined outside this line range or in prerequisite headers, including `_mm256_undefined_si256`, `_mm256_setzero_si256`, `_MM_PERM_ENUM`, and many public vector typedefs.
