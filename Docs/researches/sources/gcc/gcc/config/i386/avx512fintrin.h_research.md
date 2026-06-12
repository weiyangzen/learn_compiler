# Research: sources/gcc/gcc/config/i386/avx512fintrin.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_0fc27c273eab_0001: lines 1-8187
- chunk_e10300fb2db5_0002: lines 8188-16430
- chunk_d513337baaa2_0003: lines 16431-16607

## Synthesized Findings

### chunk_0fc27c273eab_0001 lines 1-8187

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


### chunk_e10300fb2db5_0002 lines 8188-16430

# Chunk Research: chunk_e10300fb2db5_0002

Source path: `sources/gcc/gcc/config/i386/avx512fintrin.h`
Line range: 8188-16430

## Scope

This chunk is the central and late body of GCC's AVX-512F intrinsic header. It contains inline and macro definitions for many `_mm512_*` C intrinsics, mapping public Intel-style APIs onto GCC `__builtin_ia32_*` operations, vector casts, GNU vector arithmetic, helper intrinsics from earlier in the same header, and helper intrinsics from SSE/AVX headers included by `immintrin.h`.

The range starts inside an `extern __inline` definition for `_mm512_mask_cvtt_roundps_epu32`; the `extern __inline __m512i` declaration and opening `#ifdef __OPTIMIZE__` for the surrounding conversion group are before this chunk. The range ends inside `_mm512_mask_reduce_and_epi64`; the function body and subsequent 64-bit/double reductions are outside this chunk.

## APIs And Entry Points

The chunk defines user-facing AVX-512F intrinsic APIs. Nearly all are `extern __inline` with `__gnu_inline__`, `__always_inline__`, and `__artificial__`; immediate-operand forms are usually guarded by `#ifdef __OPTIMIZE__` and replaced by macros in the `#else` branch so non-optimized builds still accept required constant immediate arguments.

Main API groups visible in this chunk:

- Floating/integer conversion and truncation:
  - `_mm512_cvt_roundps_epi32`, `_mm512_cvt_roundps_epu32`, `_mm512_cvtt_roundps_epi32`, `_mm512_cvtt_roundps_epu32`, mask and maskz variants.
  - Narrowing packed integer conversions from epi32/epi64 to epi8/epi16/epi32, with signed saturation (`cvtse*`), unsigned saturation (`cvtuse*`), store forms, mask merge forms, and maskz forms.
  - Integer-to-floating and floating-to-integer conversions among `ps`, `pd`, `epi32`, `epu32`, `epi64`-source narrow forms, half precision (`ph`), and scalar extraction `_mm512_cvtsd_f64`, `_mm512_cvtss_f32`, `_mm512_cvtsi512_si32`.
- Lane extraction/insertion:
  - `_mm512_extractf64x4_pd`, `_mm512_extractf32x4_ps`, `_mm512_extracti64x4_epi64`, `_mm512_extracti32x4_epi32`.
  - `_mm512_insertf32x4`, `_mm512_inserti32x4`, `_mm512_insertf64x4`, `_mm512_inserti64x4`, plus mask and maskz variants.
- Unaligned and streaming memory:
  - `_mm512_loadu_*`, `_mm512_storeu_*`, mask load/store forms for `ps`, `pd`, `epi32`, `epi64`, and `si512`.
  - `_mm512_stream_si512`, `_mm512_stream_ps`, `_mm512_stream_pd`, `_mm512_stream_load_si512`.
- Permutes, shuffles, blends, unpacking, and movement:
  - `permutevar`, `permutex`, `permutexvar`, and `permutex2var` families for 32/64-bit integer and float/double lanes.
  - `shuffle_ps/pd`, `alignr_epi32/epi64`, `movehdup_ps`, `moveldup_ps`, `movedup_pd`.
  - `unpacklo/unpackhi` for integer, `ps`, and `pd`.
  - `_mm512_mask_blend_pd/ps/epi64/epi32`.
- Integer bitwise, rotate, test, compare, min/max:
  - `and`, `andnot`, `or`, `xor` for whole `si512` and typed 32/64-bit forms, with mask/maskz variants.
  - Immediate rotates `_mm512_rol_*`, `_mm512_ror_*`.
  - `_mm512_test*_mask` and `_mm512_testn*_mask`.
  - Signed/unsigned integer comparisons for eq, gt, ge, le, lt, neq, plus generic `_mm512_cmp_*_mask` predicates and `_MM_CMPINT_*` constants.
  - Signed/unsigned min/max for epi32/epi64/epu32/epu64.
- Floating arithmetic and comparison:
  - `sqrt`, `add`, `sub`, `mul`, `div`, `min`, `max`, `scalef` for `ps` and `pd`, plus mask/maskz variants.
  - FMA families: `fmadd`, `fmsub`, `fmaddsub`, `fmsubadd`, `fnmadd`, `fnmsub`, including mask, mask3, and maskz variants.
  - `_mm512_cmp_pd_mask`, `_mm512_cmp_ps_mask`, named comparison predicates for eq/lt/le/unord/neq/nlt/nle/ord.
- Gather/scatter, compress/expand, and mask registers:
  - i32/i64 gather and scatter for `ps`, `pd`, `epi32`, and `epi64`, with full-mask and explicit-mask forms.
  - Compress/expand register and unaligned memory forms for `ps`, `pd`, `epi32`, and `epi64`.
  - `_mm512_kand`, `_mm512_kandn`, `_mm512_kor`, `_mm512_kortestz`, `_mm512_kortestc`, `_mm512_kxnor`, `_mm512_kxor`, `_mm512_knot`, `_mm512_kunpackb`, `_mm512_kmov`.
- Rounding, exponent, mantissa, fixup, abs, casts, and zext:
  - `getexp`, `getmant`, `roundscale`, `fixupimm` with current-direction and explicit-rounding forms.
  - `_mm512_floor_*`, `_mm512_ceil_*`, `_mm512_abs_ps`, `_mm512_abs_pd`.
  - Zero-cost cast intrinsics between `__m512`, `__m512d`, `__m512i` and extraction or extension casts to/from 128/256-bit vectors.
- Reductions:
  - 32-bit integer add/mul/and/or and min/max reductions, including mask variants.
  - Float add/mul/min/max reductions, including mask variants.
  - Start of 64-bit integer add/mul/and/or reductions and mask variants; this chunk cuts off inside `_mm512_mask_reduce_and_epi64`.

## Control Flow And Implementation Pattern

There is no complex runtime control flow in the intrinsic wrappers. Most functions immediately return one expression or call one builtin. The meaningful control flow is compile-time structure:

- Repeated `#ifdef __OPTIMIZE__` blocks choose between inline functions and macros for intrinsics whose immediate operands must remain compile-time constants. The macro branches cast arguments and forward to the same GCC builtins.
- Full-mask intrinsics pass all-ones masks such as `(__mmask16)-1`, `(__mmask8)-1`, `0xFFFF`, or `0xFF`.
- Masked merge intrinsics pass the old destination (`__W`, `__O`, or `__v1_old`) to the builtin so inactive lanes are preserved.
- Maskz intrinsics pass an explicit zero vector, typically `_mm512_setzero_*`, `_mm256_setzero_*`, or `_mm_setzero_*`, so inactive lanes zero.
- Unmasked vector arithmetic sometimes uses GNU vector operators directly, for example `(__v8df)__A + (__v8df)__B`, while masked arithmetic uses `__builtin_ia32_*_mask` with `_MM_FROUND_CUR_DIRECTION`.
- Gather wrappers allocate local old-value and mask temporaries only to pass `_mm512_undefined_*` or `_mm256_undefined_*` plus a full mask to the gather builtin. Scatter wrappers have side effects only through their memory builtin calls.
- Reduction helpers repeatedly redefine `__MM512_REDUCE_OP`. Each macro extracts 256-bit halves, reduces to 128-bit halves, shuffles lanes, then returns a scalar lane. Mask reductions first replace inactive lanes with an operation identity value: zero for add/or, one for multiply, all ones for bitwise and, signed/unsigned extrema for min/max, and infinities for floating min/max.

## State And Data

This chunk introduces no persistent mutable state and no global objects. All state is local to inline wrappers and reduction macros:

- Mask operands are `__mmask8` for 8-lane 64-bit/double vectors and `__mmask16` for 16-lane 32-bit/float vectors.
- Vector state is represented through GCC internal vector types such as `__v16sf`, `__v8df`, `__v16si`, `__v8di`, `__v16hi`, `__v16qi`, and unsigned vector aliases.
- Memory state is affected by store, scatter, compress-store, expand-load, stream store, and stream load intrinsics. Pointer arguments are cast directly to builtin-expected vector/scalar pointer types.
- Predicate constants `_MM_CMPINT_EQ`, `_MM_CMPINT_LT`, `_MM_CMPINT_LE`, `_MM_CMPINT_UNUSED`, `_MM_CMPINT_NE`, `_MM_CMPINT_NLT`, `_MM_CMPINT_GE`, `_MM_CMPINT_NLE`, and `_MM_CMPINT_GT` are defined in this chunk for integer compare predicate selection.
- `__MM512_REDUCE_OP` is intentionally undefined and redefined several times. Its current definition is local by convention, not by C scoping, so subsequent code must `#undef` before redefining.

Important invariants:

- Immediate operands (`const int __imm`, `__R`, `__I`, `__P`, scale arguments) are expected to satisfy builtin constraints. The header mostly forwards them and relies on GCC builtin validation.
- Merge, maskz, and unmasked variants differ only in passthrough vector and mask value; changing a passthrough from undefined to zero or old value changes API semantics.
- Cast intrinsics are intended to be no-code reinterpretations or low-half extractions/extensions. Some 128/256 extraction casts are implemented through earlier extract intrinsics in this same chunk.
- Rounding-sensitive wrappers consistently use `_MM_FROUND_CUR_DIRECTION` unless they are explicit `_round*` APIs that accept an `__R` rounding operand.

## Dependencies

Visible dependencies include:

- Types and macros defined before this chunk or in included x86 intrinsic headers: `__m512`, `__m512d`, `__m512i`, `__m512_u`, `__m512d_u`, `__m512i_u`, `__m256`, `__m256d`, `__m256i`, `__m128`, `__m128d`, `__m128i`, `__mmask8`, `__mmask16`, `_MM_FROUND_CUR_DIRECTION`, `_CMP_*`, `_MM_MANTISSA_NORM_ENUM`, and `_MM_MANTISSA_SIGN_ENUM`.
- GCC target builtins in the `__builtin_ia32_*` namespace, covering conversion, move, extract/insert, load/store, permute, compare, gather/scatter, compress/expand, k-mask, fixup, getexp/getmant, roundscale, arithmetic, FMA, and reduction helper operations.
- Helper intrinsics and constructors defined earlier or elsewhere: `_mm512_undefined_*`, `_mm512_setzero_*`, `_mm512_set1_*`, `_mm256_undefined_*`, `_mm256_setzero_*`, `_mm_undefined_*`, `_mm_setzero_*`, `_mm256_extracti128_si256`, `_mm256_extractf128_ps`, `_mm256_min/max*`, `_mm_min/max*`, and the `_mm512_mask_mov_*`/`_mm512_maskz_mov_*` family.
- GNU C vector extensions and compound literals are used in reductions and direct bitwise/arithmetic wrappers.
- `__OPTIMIZE__` controls whether some APIs are emitted as inline functions or macros.

## Risks

- This file is API glue: small cast, mask-width, passthrough, or builtin-name mistakes silently change user-visible intrinsic semantics.
- The macro fallback branches evaluate arguments through macro expansion. They preserve immediate constraints but can have different multiple-evaluation and diagnostic behavior than inline functions if edited carelessly.
- Some memory wrappers cast `void *` directly to vector or scalar pointer types. Correctness depends on the builtin's unaligned/streaming semantics and on callers meeting intrinsic alignment and scale requirements.
- Gather/scatter scale arguments are forwarded to builtins; invalid scales are expected to be diagnosed by GCC, not by this header.
- Reduction macros use signed C/GNU vector arithmetic for add/mul reductions. Overflow behavior is whatever the vector operations and target lowering provide; these are intrinsic semantics, not checked arithmetic.
- `__MM512_REDUCE_OP` is a shared macro name. Missing an `#undef` or moving code across a reduction macro boundary can break later reductions or leak an unintended macro body.
- Several helper functions in this chunk call intrinsics defined earlier in the same chunk (`_mm512_extract*`, `_mm512_insert*`, `_mm512_mask_mov_*`), so reordering can introduce declaration or macro-mode issues.
- The range begins and ends inside constructs. A merged report must validate preprocessor balance and full function boundaries with neighboring chunks.

## Unresolved Cross-Chunk References

- The opening `extern __inline __m512i` and `#ifdef __OPTIMIZE__` for `_mm512_mask_cvtt_roundps_epu32` are before line 8188, along with related `_mm512_cvtt_roundps_*` definitions.
- Header guards, target pragmas, AVX-512F enable/disable handling, base typedefs, vector typedefs, enum definitions, and many helper constructors are defined before this chunk.
- `_mm512_mask_mov_epi32`, `_mm512_maskz_mov_epi32`, `_mm512_mask_mov_epi64`, `_mm512_maskz_mov_epi64`, `_mm512_mask_mov_ps`, `_mm512_maskz_mov_ps`, and other movement helpers are referenced by reductions but defined outside this visible range.
- The body of `_mm512_mask_reduce_and_epi64` continues after line 16430, followed by `_mm512_mask_reduce_or_epi64`, 64-bit min/max reductions, double reductions, the final `#undef __MM512_REDUCE_OP`, and the header's target pragma pop/guard close.
- Runtime lowering of every `__builtin_ia32_*` dependency lives in GCC backend builtin definitions and instruction selection code outside this header.


### chunk_d513337baaa2_0003 lines 16431-16607

# Chunk Research: chunk_d513337baaa2_0003

Source path: `sources/gcc/gcc/config/i386/avx512fintrin.h`
Line range: 16431-16607

## Scope

This chunk is the final portion of GCC's AVX-512F intrinsic header. It finishes the 64-bit integer horizontal-reduction helpers, defines double-precision floating-point horizontal-reduction helpers, then tears down the local reduction macro and closes the AVX-512F target-option guard and include guard.

The range starts in the body of `_mm512_mask_reduce_and_epi64`, after its masked input preparation was defined in the previous chunk. It then covers:

- `_mm512_mask_reduce_or_epi64`
- signed 64-bit min/max reductions and masked variants
- unsigned 64-bit min/max reductions and masked variants
- double-precision add/multiply reductions and masked variants
- double-precision min/max reductions and masked variants
- final `#undef __MM512_REDUCE_OP`
- final `__DISABLE_AVX512F__` cleanup and `_AVX512FINTRIN_H_INCLUDED` close

## APIs

All public entry points in this chunk are `extern __inline` functions with GCC intrinsic-header attributes `__gnu_inline__`, `__always_inline__`, and `__artificial__`.

The integer APIs operate on `__m512i` and return scalar `long long` or `unsigned long long`:

- `_mm512_mask_reduce_or_epi64(__mmask8 __U, __m512i __A) -> long long`
- `_mm512_reduce_min_epi64(__m512i __A) -> long long`
- `_mm512_reduce_max_epi64(__m512i __A) -> long long`
- `_mm512_mask_reduce_min_epi64(__mmask8 __U, __m512i __A) -> long long`
- `_mm512_mask_reduce_max_epi64(__mmask8 __U, __m512i __A) -> long long`
- `_mm512_reduce_min_epu64(__m512i __A) -> unsigned long long`
- `_mm512_reduce_max_epu64(__m512i __A) -> unsigned long long`
- `_mm512_mask_reduce_min_epu64(__mmask8 __U, __m512i __A) -> unsigned long long`
- `_mm512_mask_reduce_max_epu64(__mmask8 __U, __m512i __A) -> unsigned long long`

The floating-point APIs operate on `__m512d` and return scalar `double`:

- `_mm512_reduce_add_pd(__m512d __A) -> double`
- `_mm512_reduce_mul_pd(__m512d __A) -> double`
- `_mm512_mask_reduce_add_pd(__mmask8 __U, __m512d __A) -> double`
- `_mm512_mask_reduce_mul_pd(__mmask8 __U, __m512d __A) -> double`
- `_mm512_reduce_min_pd(__m512d __A) -> double`
- `_mm512_reduce_max_pd(__m512d __A) -> double`
- `_mm512_mask_reduce_min_pd(__mmask8 __U, __m512d __A) -> double`
- `_mm512_mask_reduce_max_pd(__mmask8 __U, __m512d __A) -> double`

The chunk also redefines the local implementation macro `__MM512_REDUCE_OP(op)` twice: first for 64-bit integer min/max reductions, then for double arithmetic reductions, then again for double min/max reductions.

## Control Flow

The visible functions are straight-line inline implementations with no branches or loops. Masked functions first replace inactive lanes with an operation-specific identity value, then invoke the active `__MM512_REDUCE_OP` macro.

For 64-bit integer min/max reductions, the macro performs a tree reduction across eight lanes:

1. `_mm512_shuffle_i64x2(__A, __A, 0x4e)` swaps 256-bit halves.
2. `_mm512_min_epi64`, `_mm512_max_epi64`, `_mm512_min_epu64`, or `_mm512_max_epu64` combines the original vector with the shuffled vector.
3. `__builtin_shuffle` on `__v8di` permutes lane pairs across 128-bit positions.
4. A second vector min/max combines those pairs.
5. A second `__builtin_shuffle` swaps adjacent 64-bit lanes.
6. A final vector min/max produces a vector with the scalar reduction in lane 0, returned as `__T6[0]`.

For double add/multiply reductions, the macro reduces eight doubles by extracting high and low 256-bit halves, combining them with vector `+` or `*`, extracting high and low 128-bit halves, combining again, then reducing the last two scalar lanes with `__T6[0] op __T6[1]`.

For double min/max reductions, the macro follows the same 512-to-256-to-128 tree shape but uses `_mm256_min_pd`, `_mm256_max_pd`, `_mm_min_pd`, and `_mm_max_pd`. It then swaps the two remaining lanes with `__builtin_shuffle` and returns lane 0 of the final min/max.

At the end of the file, `__MM512_REDUCE_OP` is undefined. If this header temporarily enabled AVX-512F earlier, `__DISABLE_AVX512F__` is undefined and `#pragma GCC pop_options` restores the previous target options. The include guard is then closed.

## State and Invariants

There is no persistent runtime state. The only mutable-looking state is local SSA-style temporaries (`__T1` through `__T8`) and masked reassignment of parameter `__A`.

Important invariants:

- Masked reductions use identity elements for inactive lanes: `0` for OR/add/max unsigned, `1` for multiply, all ones for AND/unsigned min, `__LONG_LONG_MAX__` for signed min, `-__LONG_LONG_MAX__ - 1` for signed max, `+inf` for double min, and `-inf` for double max.
- The integer min/max macro assumes exactly eight 64-bit lanes in `__m512i` and indexes the final `__v8di` vector at element 0.
- The double macros assume exactly eight 64-bit floating-point lanes in `__m512d`, reduced through two `__m256d` halves and then two `__m128d` halves.
- `__MM512_REDUCE_OP` is intentionally reused for several unrelated macro bodies; each `#undef`/`#define` pair controls the meaning of following functions.
- The final `#undef __MM512_REDUCE_OP` prevents the private helper macro from leaking to users after including the header.
- Header availability depends on the surrounding include guard and target-option machinery outside this chunk.

## Dependencies

This chunk depends on AVX-512F vector types, masks, and helper intrinsics defined earlier in this header or in related x86 intrinsic headers:

- vector and mask types: `__m512i`, `__m512d`, `__m256d`, `__m128d`, `__v8di`, `__mmask8`
- mask movement helpers: `_mm512_maskz_mov_epi64`, `_mm512_mask_mov_epi64`, `_mm512_maskz_mov_pd`, `_mm512_mask_mov_pd`
- constants: `_mm512_set1_epi64`, `_mm512_set1_pd`, `__LONG_LONG_MAX__`, `__builtin_inf()`
- integer shuffles and reductions: `_mm512_shuffle_i64x2`, `_mm512_min_epi64`, `_mm512_max_epi64`, `_mm512_min_epu64`, `_mm512_max_epu64`
- double extraction and min/max helpers: `_mm512_extractf64x4_pd`, `_mm256_extractf128_pd`, `_mm256_min_pd`, `_mm256_max_pd`, `_mm_min_pd`, `_mm_max_pd`
- GCC vector extensions and builtins: vector arithmetic on `__m256d`/`__m128d`, vector element indexing, and `__builtin_shuffle`
- preprocessor state from earlier in the file: `__DISABLE_AVX512F__`, `#pragma GCC push_options`, and the include guard `_AVX512FINTRIN_H_INCLUDED`

## Risks

- The chunk starts at line 16431 inside `_mm512_mask_reduce_and_epi64`; its input identity setup is outside the requested range. A standalone reader could miss that inactive AND lanes are filled with all ones before the visible macro call.
- `__MM512_REDUCE_OP` is a heavily overloaded local macro. Moving functions across macro redefinitions or omitting an `#undef` would silently change generated semantics.
- Mask identity values are operation-specific. A wrong inactive-lane value would only affect masked calls and could be missed by tests that use full masks.
- Signed and unsigned 64-bit min/max share the same lane type cast path but call different intrinsic names. Accidentally using signed helpers for `_epu64` would break values above `LLONG_MAX`.
- Floating-point min/max semantics depend on the underlying `_mm*_min_pd` and `_mm*_max_pd` behavior, including NaN and signed-zero handling. Replacing these with scalar comparisons may not be equivalent.
- The double add/multiply reductions use vector arithmetic operators rather than named intrinsics. This relies on GCC vector extension semantics in system headers.
- The final target-option pop must remain paired with earlier push/disable logic. Removing it can leak AVX-512F target options into subsequent included code.

## Unresolved Cross-Chunk References

- The full body of `_mm512_mask_reduce_and_epi64` begins before line 16431.
- The preceding `__MM512_REDUCE_OP` definition for 64-bit integer add/multiply/and/or reductions is before this chunk.
- Type definitions and most primitive intrinsics used here are declared earlier in `avx512fintrin.h` or in included x86 intrinsic headers.
- The opening include guard and the earlier `__DISABLE_AVX512F__`/`#pragma GCC push_options` setup are outside this chunk.
- Tests or generated documentation that validate these intrinsic wrappers are outside the requested range.

