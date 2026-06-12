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
