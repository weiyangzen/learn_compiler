# Research: sources/gcc/gcc/config/aarch64/arm_neon.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_36a88f1616dd_0001: lines 1-8681
- chunk_c8e8f844206a_0002: lines 8682-17396
- chunk_aca55271ddc8_0003: lines 17397-25981
- chunk_3e69867fe298_0004: lines 25982-28634

## Synthesized Findings

### chunk_36a88f1616dd_0001 lines 1-8681

# Chunk Research: chunk_36a88f1616dd_0001

Source path: `sources/gcc/gcc/config/aarch64/arm_neon.h`  
Line range: 1-8681

## Scope And Purpose

This chunk is the opening third of GCC's public AArch64 NEON intrinsic header. It establishes the include guard, enables a local target option scope for base SIMD, imports scalar and private AArch64 vector type definitions, defines internal lane helper macros, then exports a large set of `__extension__ extern __inline` intrinsic wrappers.

The visible API surface covers:

- Base vector arithmetic and logical intrinsics from `vadd_*` through `vsub*`, `vqadd*`, `vqsub*`, `vqabs*`, `vqneg*`, `vqdmulh*`, and `vqrdmulh*`.
- Lane creation/access/update helpers: `vcreate_*`, `vget_lane_*`, `vgetq_lane_*`, `vset_lane_*`, `vsetq_lane_*`, and `vcombine_*`.
- Multiply-accumulate/subtract, widening, narrowing, pairwise, shift-narrow, reciprocal estimate, test, table lookup, and structure lane store families.
- "Optimal implementations" beginning at line 6523 for `vabd`, `vabs`, scalar `vaddd`, reductions `vaddv`, bit select `vbsl`, ARMv8.1-A RDMA intrinsics, AES intrinsics, absolute compare families, equality comparisons, greater/less comparisons, and zero-comparison families.
- The chunk ends inside the `vclez - vector` section after the declaration/attributes for the next `uint8x16_t` wrapper, so the `vclezq_s8` function body and subsequent comparison intrinsics are cross-chunk continuations.

## Header Setup And Internal Macros

Lines 27-37 define `_AARCH64_NEON_H_`, push GCC options, set `#pragma GCC target ("+nothing+simd")`, include `<stdint.h>`, `<arm_private_fp8.h>`, and `<arm_private_neon_types.h>`, and register the header through `#pragma GCC aarch64 "arm_neon.h"`. The private type header is a hard dependency for vector typedefs such as `int8x8_t`, tuple types such as `int8x8x2_t`, scalar aliases such as `float16_t`, and internal SIMD pointer cast types such as `__builtin_aarch64_simd_qi`.

Lines 39-40 define integer constant casts used later by helper constructors and scalar comparison constants. Lines 42-162 define families of `__aarch64_vdup*_lane*` macros. These are internal dispatch shims that concatenate type suffixes and call `vdup*_n_*` on a lane extracted with `__aarch64_vget_lane_any`. Many public duplicate-by-lane intrinsics are outside this chunk, so these macros are unresolved producers for later chunks.

Lines 165-193 define lane counting, lane bounds checking, endian-aware lane remapping, lane extraction, and lane setting:

- `__AARCH64_NUM_LANES` derives lane count from vector object size.
- `__AARCH64_LANE_CHECK` delegates immediate/index validity to `__builtin_aarch64_im_lane_boundsi`.
- `__aarch64_lane` reverses logical indices under `__AARCH64EB__`; little-endian keeps the requested index unchanged.
- `__aarch64_vget_lane_any` and `__aarch64_vset_lane_any` use GNU statement expressions, run the lane check, apply endian remapping, and read or update the vector element.

These macros are central state-free helpers: they do not keep global state, but they enforce ABI-visible lane numbering behavior and compile-time diagnostics for all lane wrappers in this chunk and later chunks.

## API Families And Control Flow

Most functions are one-basic-block inline wrappers. Control flow is normally a direct return of a GNU vector expression, an AArch64 target builtin, or a compound literal. There are no loops, allocations, or persistent mutable globals in this chunk.

Base arithmetic and logical wrappers start at line 196. Simple same-width operations such as `vadd_*`, `vaddq_*`, `vdiv*`, `vmul*`, `vand*`, `vorr*`, `veor*`, `vbic*`, `vorn*`, `vsub*`, and many comparison functions use native GNU vector operators (`+`, `-`, `*`, `/`, `&`, `|`, `^`, comparisons). Widening, narrowing, saturating, halving, rounded, high-half, and scalar forms call `__builtin_aarch64_*` entry points.

Lane APIs at lines 2591-2984 expose typed wrappers around the lane macros. `vget_lane_*` and `vgetq_lane_*` return scalar elements; `vset_lane_*` and `vsetq_lane_*` return a copy of the vector with one element replaced. The important control-flow dependency is the macro-level bounds check before the element access/update. `vcombine_*` at lines 2992-3083 builds 128-bit vectors from two 64-bit halves by calling `__builtin_aarch64_combine*`-style builtins.

The "temporary inline asm implementations" label at line 3090 names a block that is currently implemented mostly through AArch64 builtins in the visible source. It covers `vaba*`, `vabal*`, `vabd*`, reductions, multiply-accumulate/subtract, `vmovl`, `vmovn`, shift/narrow operations, reciprocal estimate, polynomial insert/shift, `vtst`, and structure lane stores. Although the comment mentions inline asm, the visible bodies are builtin calls and small vector composition helpers.

Structure lane stores at lines 5553-6217 (`vst2_lane_*`, `vst2q_lane_*`, `vst3_lane_*`, `vst3q_lane_*`, `vst4_lane_*`, `vst4q_lane_*`) are the first functions with visible memory side effects. They cast user pointers to internal `__builtin_aarch64_simd_*` pointer types and call `__builtin_aarch64_st{2,3,4}_lane*` variants. They do not perform runtime null, alignment, or alias checks in this header; correctness is delegated to the intrinsic contract and backend code generation.

Table intrinsics at lines 6295-6518 cover `vqtbl1*`, `vqtbx1*`, and legacy `vtbl{1,2,3,4}_*`/`vtbx2_*`. The legacy forms construct temporary 128-bit or tuple vectors using `vcombine_*` and zero vectors from `vcreate_*` before calling `qtbl`/`qtbx` builtins. These functions are local examples of intra-header API dependencies: earlier `vcombine_*` and `vcreate_*` wrappers are used as implementation helpers, not only as exported APIs.

The "optimal implementations in approved order" section starts at line 6523. It reintroduces some families in a maintained order and uses newer or more direct builtins where appropriate. Examples include `vabds_f32`, `vabdd_f64`, vector `vabd*`, `vabs*`, scalar `vabsd_s64`, `vaddd_*`, `vaddv*`, `vbsl*`, ARMv8.1-A `vqrdmlah*`/`vqrdmlsh*`, AES `vaeseq_u8`/`vaesdq_u8`/`vaesmcq_u8`/`vaesimcq_u8`, polynomial 64-bit multiply, and comparison families.

Target-feature-gated sections use nested pragma option scopes. Lines 7006-7259 push `+nothing+rdma` for ARMv8.1-A rounded doubling multiply-add/subtract intrinsics and then pop it. Lines 7265 onward push `+nothing+aes` for AES wrappers. The AES scope has not visibly closed by line 8681, so the pop and any next feature section are cross-chunk concerns.

## State And Data Semantics

The header has no runtime global state. State consists of:

- Compiler option state managed by `#pragma GCC push_options`, `#pragma GCC target`, and later `pop_options`.
- Macro namespace state for internal helpers; this chunk defines helpers but does not reach the file-end cleanup `#undef` block.
- Value state inside inline wrappers, limited to parameters, return values, local temporaries for table lookups, and temporary tuple/vector values.
- Memory state in `vst{2,3,4}{q}_lane_*`, where pointed-to storage is written by backend builtins.

Comparison wrappers return all-ones masks or zero masks, either by casting GNU vector comparison results to unsigned vector mask types or by scalar ternaries returning `-1`, `-1ll`, or zero. This mask convention is an ABI/API contract for NEON intrinsics and is repeated across `vceq`, `vceqz`, `vcge`, `vcgez`, `vcgt`, `vcgtz`, `vcle`, and `vclez`.

Endian handling is concentrated in the lane macros. Direct vector expressions and most builtins operate on GCC vector semantics; lane public APIs remap through `__aarch64_lane` where an architectural lane index is required.

## Dependencies

Visible source dependencies:

- `<stdint.h>` for fixed-width scalar integer types.
- `<arm_private_fp8.h>` and `<arm_private_neon_types.h>` for AArch64 scalar/vector/tuple typedefs and internal builtin pointer types.
- GCC GNU C extensions: `__extension__`, statement expressions, vector subscripting, vector arithmetic/comparison operators, compound literals, `extern __inline`, and attributes `__always_inline__`, `__gnu_inline__`, `__artificial__`.
- GCC AArch64 target builtins such as `__builtin_aarch64_saddlv8qi`, `__builtin_aarch64_st2_lanev4hf`, `__builtin_aarch64_qtbl1v8qi_*`, `__builtin_aarch64_reduc_plus_scal_*`, `__builtin_aarch64_sqrdmlah*`, and crypto builtins.
- Target option pragmas for base SIMD, RDMA, and AES feature subsets.

Internal dependencies within this chunk:

- `vget_lane_*` and `vset_lane_*` depend on the lane macros.
- `vabd_f64` calls `vabdd_f64` and `vget_lane_f64`.
- Legacy table functions call earlier `vcombine_*` and `vcreate_*` wrappers.
- Zero-comparison and scalar/vector comparison families rely on constants from `__AARCH64_INT64_C` for 64-bit signed comparisons.

## Risks And Maintenance Notes

- The header is highly repetitive and generated-looking. Any manual edit can easily introduce a mismatch between suffix, vector type, builtin name, signedness overload suffix, or return mask type.
- Lane-bound behavior depends on `__builtin_aarch64_im_lane_boundsi` and macro statement expressions. If a wrapper bypasses these macros, it can produce inconsistent diagnostics or wrong big-endian lane selection.
- Big-endian lane reversal is subtle: direct vector indexing in helper macros is intentionally remapped, while builtin calls may expect architectural or GCC vector ordering depending on the builtin.
- Store-lane wrappers cast public scalar pointers to internal SIMD pointer types and trust the backend. Type-based aliasing, alignment assumptions, and null pointers are not defended in the header.
- Scalar saturating/absolute operations contain edge-case overflow semantics. For example `vabsd_s64` intentionally casts through unsigned to avoid problematic signed negation behavior and references a testcase in comments.
- Feature pragma balancing is cross-chunk-sensitive. This chunk opens the base SIMD option scope at line 30 and opens feature scopes later; it does not contain the final file cleanup or all corresponding pops.
- The chunk boundary splits a function declaration sequence at lines 8679-8681. A per-file merge must reconcile this with the next chunk before summarizing the complete comparison API.

## Unresolved Cross-Chunk References

- Public duplicate-by-lane APIs using `__aarch64_vdup*_lane*` macros are defined later, outside this line range.
- File-end cleanup is outside this chunk: the `#undef` cleanup for internal macros, final `#pragma GCC pop_options`, and closing include guard are not visible here.
- The AES target-option scope opened before `vaes` wrappers has not visibly closed within this chunk.
- The `vclez - vector` family is incomplete at the chunk boundary. The next chunk should include the continuation beginning with the `uint8x16_t` wrapper whose declaration/attributes start at lines 8679-8681, likely followed by remaining `vclezq_*` and scalar less/equal-zero families.
- Additional architecture extension sections after AES, plus BF16, dot-product, SHA, SM4, FP16/FML, I8MM, and final polynomial reinterpret helpers seen elsewhere in the file are not part of this chunk.


### chunk_c8e8f844206a_0002 lines 8682-17396

# Chunk Research: chunk_c8e8f844206a_0002

Source: `sources/gcc/gcc/config/aarch64/arm_neon.h`  
Line range: 8682-17396

## Scope Summary

This chunk is a dense sequence of `__extension__ extern __inline` AArch64 NEON ACLE intrinsic wrappers. Each API is marked `__always_inline__`, `__gnu_inline__`, and `__artificial__`, so the header exposes source-level C functions that lower directly to GCC vector operations or AArch64 target builtins.

The chunk begins inside the `vclezq_*` family at line 8682 and ends at line 17396 immediately after the return type for `vnegq_s32`; that function body and following `vnegq_s64`/`vpadd` material are outside this chunk.

## API Families Covered

- Comparison wrappers:
  - `vclezq_s8`, `vclezq_s16`, `vclezq_s32`, `vclezq_s64`
  - scalar `vclezs_f32`, `vclezd_s64`, `vclezd_f64`
  - vector and scalar `vclt*` and `vcltz*`
  - These mostly use GNU vector comparison syntax, returning all-bits-set masks cast to unsigned vector/scalar result types.

- Count and bit-count wrappers:
  - `vcls*`, `vclz*`, `vcnt*`
  - These call `__builtin_aarch64_clrsb*`, `__builtin_aarch64_clz*`, and `__builtin_aarch64_popcount*`, with casts for unsigned and polynomial views.

- Lane copy, duplicate, extract, and move wrappers:
  - `vcopy_lane*`, `vcopy_laneq*`, `vcopyq_lane*`, `vcopyq_laneq*`
  - `vdup_n*`, `vdupq_n*`, `vdup_lane*`, `vdup_laneq*`, `vdupq_lane*`, `vdupq_laneq*`
  - scalar lane extracts `vdupb_*`, `vduph_*`, `vdups_*`, `vdupd_*`
  - `vmov_n*`, `vmovq_n*`
  - These rely heavily on shared helper macros/functions such as `__aarch64_vget_lane_any`, `__aarch64_vset_lane_any`, and the typed `__aarch64_vdup*` helpers defined outside this chunk.

- Conversion wrappers:
  - Width conversion: `vcvt_f16_f32`, `vcvt_high_f16_f32`, `vcvt_f32_f64`, `vcvt_high_f32_f64`, `vcvt_f32_f16`, `vcvt_f64_f32`, `vcvt_high_f32_f16`, `vcvt_high_f64_f32`
  - Fixed-point scaled conversions: `vcvt*_n_*`
  - Integer/float conversions: `vcvt*_f*_*`, `vcvt*_*_f*`
  - Rounding-mode variants: `vcvta*`, `vcvtm*`, `vcvtn*`, `vcvtp*`
  - Most vector forms call AArch64 builtins; some scalar and single-lane forms use casts, lane extraction, or scalar compiler builtins such as `__builtin_llfloor`, `__builtin_llceil`, `__builtin_ifloorf`, and `__builtin_iceilf`.

- Extract/extension wrappers:
  - `vext*` and `vextq*`
  - These perform lane range validation with `__AARCH64_LANE_CHECK`, then use `__builtin_shuffle`.
  - Big-endian handling is explicitly split with `#ifdef __AARCH64EB__`; shuffle masks reverse operand order and adjust indices for big-endian targets.

- Fused and non-fused multiply-add/subtract:
  - `vfma*`, `vfms*`, lane and laneq forms
  - `vmla*`, `vmls*`, lane and laneq forms
  - Floating fused forms use `__builtin_aarch64_fma*` or scalar `__builtin_fma`/`__builtin_fmaf`. Integer lane forms are expressed directly as vector arithmetic with scalar lane extraction.

- Load wrappers:
  - `vld1*`, `vld1q*`
  - structure loads `vld1_x2`, `vld1_x3`, `vld1_x4` and q variants
  - duplicate loads `vld1_dup*`, `vld1q_dup*`, `vld2_dup*`, `vld3_dup*`, `vld4_dup*` and q variants
  - lane loads `vld1_lane*`, `vld1q_lane*`, `vld2_lane*`, `vld2q_lane*`, `vld3_lane*`, `vld3q_lane*`, `vld4_lane*`, `vld4q_lane*`
  - interleaved loads `vld2*`, `vld3*`, `vld4*` and q variants
  - `vldrq_p128`
  - These call many `__builtin_aarch64_ld*` builtins after casting user pointers to internal `__builtin_aarch64_simd_*` pointer types.

- RCpc3 acquire-load and store-release lane wrappers:
  - `vldap1_lane_*`, `vldap1q_lane_*`
  - `vstl1_lane_*`, `vstl1q_lane_*`
  - Lines 13214-13349 push target options and set `#pragma GCC target ("+nothing+rcpc3+simd")`, then pop options afterward. This is the only target-option state change in the chunk.

- Min/max and pairwise/reduction wrappers:
  - `vmax*`, `vmaxnm*`, `vmaxv*`, `vmaxnmv*`
  - `vmin*`, `vminnm*`, `vminv*`, `vminnmv*`
  - pairwise `vpmax*`, `vpmaxnm*`, `vpmin*`, `vpminnm*`
  - Integer forms use signed/unsigned max/min builtins with casts for unsigned vector views. Floating forms distinguish NaN-propagating (`*_nan*`) behavior from numeric-min/max (`nm`) behavior.

- Multiply and multiply-extra wrappers:
  - `vmulx*`, including scalar and lane forms
  - `vmul_lane*`, `vmul_laneq*`, scalar `vmuld_*`/`vmuls_*`, `vmulq_lane*`, `vmulq_laneq*`, `vmul_n*`, `vmulq_n*`
  - Floating `vmulx` uses AArch64 `fmulx` builtins. Ordinary multiply forms mostly use GNU vector arithmetic and lane extraction.

- Bitwise-not and negation wrappers:
  - `vmvn*` and `vmvnq*`
  - `vneg_f32`, `vneg_f64`, `vneg_s8`, `vneg_s16`, `vneg_s32`, `vneg_s64`, `vnegd_s64`, `vnegq_f32`, `vnegq_f64`, `vnegq_s8`, `vnegq_s16`
  - The chunk includes a special comment and implementation for `vnegd_s64`: it casts to `uint64_t` before negation to preserve ACLE semantics for `INT64_MIN` and avoid C signed-overflow/value-range folding issues.

## Control Flow

The wrappers are straight-line functions with no runtime loops or data-dependent branching. Control-flow variation is limited to:

- scalar ternary comparisons returning `-1`/`0` masks for scalar compare intrinsics;
- compile-time preprocessor branches in `vext*`/`vextq*` for `__AARCH64EB__`;
- `#pragma GCC push_options`, `target`, and `pop_options` around RCpc3 load/store lane wrappers;
- helper macro checks such as `__AARCH64_LANE_CHECK`, which enforce immediate lane bounds at compile time.

Most functions map one source-level intrinsic to exactly one builtin, GNU vector expression, scalar builtin, or helper call. A few single-lane vector forms construct vector literals around scalar builtin results.

## State and Side Effects

- Most wrappers are pure value transformations with no direct memory side effects.
- Load wrappers read from user-provided pointers. They do not perform null, alignment, or object-size checks in this header; correctness relies on the caller and on the target builtin semantics.
- Store-release lane wrappers in the RCpc3 section write through user-provided pointers and carry memory-ordering semantics through `__builtin_aarch64_vec_stl1_lane*`.
- The `#pragma GCC target` block temporarily changes code-generation feature availability for the acquire/release lane intrinsics only, then restores the previous target options.
- Lane-index parameters are declared `const int`; most lane operations depend on helper macros/builtins that require compile-time-valid lane constants.

## Dependencies

This chunk depends on definitions outside the line range for:

- NEON scalar, vector, and aggregate typedefs such as `int8x8_t`, `float64x2_t`, `uint8x16x4_t`, `poly128_t`, and all `x2`/`x3`/`x4` structure types.
- Helper macros/functions:
  - `__aarch64_vget_lane_any`
  - `__aarch64_vset_lane_any`
  - `__aarch64_vdup_lane_*`, `__aarch64_vdup_laneq_*`, `__aarch64_vdupq_lane_*`, `__aarch64_vdupq_laneq_*`
  - `__AARCH64_LANE_CHECK`
  - `__AARCH64_INT64_C`
- GCC vector extensions for elementwise arithmetic, comparison, bitwise-not, and vector literal initialization.
- AArch64 target builtins for conversion, count, popcount, load/store, min/max, pairwise reduction, fma, fmulx, and RCpc3 lane acquire/release operations.
- Internal builtin pointer element types such as `__builtin_aarch64_simd_qi`, `__builtin_aarch64_simd_hi`, `__builtin_aarch64_simd_si`, `__builtin_aarch64_simd_di`, `__builtin_aarch64_simd_hf`, `__builtin_aarch64_simd_sf`, and `__builtin_aarch64_simd_df`.

## Risks and Edge Cases

- The chunk starts and ends mid-family. Any generated index or merged report must account for APIs split across adjacent chunks.
- Lane APIs are sensitive to invalid lane constants. Some wrappers explicitly call `__AARCH64_LANE_CHECK`; many delegate validation to `__aarch64_vget_lane_any`, `__aarch64_vset_lane_any`, typed duplication helpers, or target builtins.
- `vext*` is endian-sensitive. The `__AARCH64EB__` shuffle masks are not interchangeable with little-endian masks.
- Load/store wrappers cast user pointers to internal SIMD pointer types. Misalignment, aliasing expectations, volatile behavior, and memory ordering are not expressed in the C wrapper signatures.
- Floating max/min APIs distinguish NaN-propagating and numeric NaN-min/max behavior through different builtins. Accidentally substituting `vmax` for `vmaxnm`, or `vmin` for `vminnm`, changes semantics.
- FMA wrappers use true fused builtins for many forms, while `vmla`/`vmls` wrappers are multiply-add/subtract forms using different builtins or plain arithmetic. These are not always interchangeable under floating-point contraction and rounding rules.
- `vnegd_s64` intentionally avoids plain signed negation to match ACLE behavior for the minimum signed 64-bit value; changing it to `-__a` would reintroduce undefined behavior/value-range issues.
- The RCpc3 section depends on target-option push/pop pairing. Removing or moving the pragmas could expose RCpc3-only builtins under the wrong target feature set or leak target options to unrelated intrinsics.

## Unresolved Cross-Chunk References

- The `vclezq_*` family begins before this chunk; only the tail of the vector less-than-or-equal-zero family is visible here.
- Helper definitions for lane access/duplication and lane validation are outside this chunk and must be researched elsewhere to fully describe diagnostic behavior for invalid lane indices.
- Type definitions for vectors and load/store aggregate return structs are outside this chunk.
- The chunk ends at line 17396 after `__extension__ extern __inline int32x4_t`; the `vnegq_s32` signature, body, following `vnegq_s64`, and subsequent `vpadd` family continue in the next chunk.
- Builtin lowering details are outside this header, in GCC AArch64 builtin and machine-description implementation files.


### chunk_aca55271ddc8_0003 lines 17397-25981

# Chunk Research: chunk_aca55271ddc8_0003

Source path: `sources/gcc/gcc/config/aarch64/arm_neon.h`
Line range: 17397-25981

## Scope Summary

This chunk is a large middle section of the AArch64 NEON intrinsic header. It defines many `__extension__ extern __inline` wrappers, almost all marked `__always_inline__`, `__gnu_inline__`, and `__artificial__`. The wrappers expose ACLE-style NEON APIs and lower them to GCC AArch64 builtins, C vector operations, scalar lane access helpers, or explicit `__builtin_shuffle` masks.

The line range starts inside the tail of the `vnegq_s32` declaration: the return type line is outside this chunk, while the attribute, function name, and body are visible at lines 17397-17401. The range also ends inside the ARMv8.2-A FP16 two-operand block after `vcalt_f16` at lines 25977-25981; the adjacent `vcaltq_f16` definition begins at line 25984 outside this chunk.

## API Families

- Negation and pairwise add: `vnegq_s32`, `vnegq_s64`, `vpadd_*`, `vpaddq_*`, and scalar pairwise reductions `vpadds_f32`, `vpaddd_f64`, `vpaddd_s64`, `vpaddd_u64` appear at lines 17397-17500. These use plain vector unary minus for negation and builtins such as `__builtin_aarch64_faddp*`, `__builtin_aarch64_addp*`, and `__builtin_aarch64_reduc_plus_scal_*`.
- Saturating integer arithmetic: `vqabs*`, `vqadd*`, `vqsub*`, `vqneg*`, `vsqadd*`, and `vuqadd*` cover scalar, vector, signed, unsigned, and mixed signed/unsigned saturating operations. These call `sqabs`, `ssadd`, `usadd`, `sssub`, `ussub`, `sqneg`, `usqadd`, and `suqadd` builtins.
- Saturating doubling multiply families: `vqdmlal*`, `vqdmlsl*`, `vqdmulh*`, `vqrdmulh*`, and `vqdmull*` cover vector, high-half, scalar, lane, laneq, and immediate-scalar forms across 16-bit-to-32-bit and 32-bit-to-64-bit variants. These wrappers are direct front ends for `sqdmlal`, `sqdmlsl`, `sqdmulh`, `sqrdmulh`, and `sqdmull` builtins.
- Narrowing and signed-to-unsigned saturation: `vqmovn*`, `vqmovun*`, `vqrshrn*`, `vqrshrun*`, `vqshrn*`, and `vqshrun*` expose saturating, narrowing, rounded, and unsigned-result narrowing conversions.
- Shift and insert/extract operations: `vqrshl*`, `vqshl*`, `vqshlu*`, `vrshl*`, `vrshr*`, `vrsra*`, `vshl*`, `vshr*`, `vsli*`, `vsra*`, and `vsri*` cover variable shifts, immediate shifts, rounded shifts, saturating shifts, long shifts, and shift-accumulate/insert forms. One-lane 64-bit vector variants often construct a vector literal from `__a[0]`/`__b[0]`.
- Table lookup and extension: `vqtbl2/3/4*` and `vqtbx2/3/4*` call q-table builtins directly. Later `vtbx1*` and `vtbx3*` are implemented manually with a range mask, `vtbl*`, and `vbsl*`; `vtbx4*` combines four 64-bit tables into two 128-bit table vectors and dispatches to qtbx2 builtins.
- Bit, reciprocal, reverse, rounding, and square root families: `vrbit*`, `vrecpe*`, `vrecps*`, `vrecpx*`, `vrev16/32/64*`, `vrnd*`, `vrnda*`, `vrndi*`, `vrndm*`, `vrndn*`, `vrndp*`, `vrndx*`, `vrsqrte*`, `vrsqrts*`, and `vsqrt*` appear in the middle of the chunk. Many are direct builtins; some 64-bit single-lane forms use `vget_lane_f64`, `vset_lane_f64`, scalar math builtins, or vector literals.
- Crypto intrinsics: lines 20692-20770 temporarily push target options to `+nothing+sha2`, define SHA1 and SHA256 wrappers (`vsha1cq_u32`, `vsha1mq_u32`, `vsha1pq_u32`, `vsha1h_u32`, `vsha1su0q_u32`, `vsha1su1q_u32`, `vsha256hq_u32`, `vsha256h2q_u32`, `vsha256su0q_u32`, `vsha256su1q_u32`), then pop target options.
- Stores: `vst1*`, `vst1q*`, `vst1_lane*`, `vst1q_lane*`, `vst1_x2/x3/x4*`, and interleaved `vst2*`, `vst3*`, `vst4*` occupy lines 21751-23340. They store vectors, lane scalars, structures of vectors, and interleaved structures through AArch64 store builtins or direct scalar assignments for simple 64-bit single-lane cases. `vstrq_p128` stores a `poly128_t` by assignment.
- Transpose, unzip, and zip families: `vtrn1/2*`, aggregate `vtrn*`, `vuzp1/2*`, aggregate `vuzp*`, `vzip1/2*`, and aggregate `vzip*` are implemented with `__builtin_shuffle` masks. Aggregate two-result functions are emitted by the local `__DEFINTERLEAVE` and `__INTERLEAVE_LIST` macros at lines 24354-24382, expanded for `uzp` at line 24927 and `zip` at line 25481, then undefined at lines 25483-25484.
- Test and compare helpers: `vtst*` and scalar `vtstd_*` return all-ones masks when bitwise `a & b` is nonzero. Vector versions use vector comparisons; 64-bit forms use `__AARCH64_INT64_C`/`__AARCH64_UINT64_C` constants.
- ARMv8.2-A FP16 intrinsics: after `#pragma GCC target ("+nothing+simd+fp16")` at lines 25494-25495, the chunk defines one-operand FP16 vector APIs (`vabs_f16`, `vceqz_f16`, zero compares, integer/FP16 conversions with several rounding modes, `vneg_f16`, reciprocal estimate, rounding, rsqrt estimate, sqrt) and begins two-operand FP16 APIs (`vadd_f16`, `vabd_f16`, absolute comparisons `vcage`, `vcagt`, `vcale`, `vcalt`) through line 25981.

## Control Flow

Most functions are straight-line wrappers with a single `return` or store expression. Control flow is limited to:

- Preprocessor target scopes: the SHA block uses `#pragma GCC push_options`, `#pragma GCC target ("+nothing+sha2")`, and `#pragma GCC pop_options`; the FP16 block starts a separate `#pragma GCC push_options`/`target ("+nothing+simd+fp16")` region that continues beyond this chunk.
- Endian branches: `vtrn*`, `vuzp*`, and `vzip*` use repeated `#ifdef __AARCH64EB__` branches to select big-endian versus little-endian shuffle masks.
- Local composition: aggregate transpose/unzip/zip functions call the corresponding `1` and `2` half-result wrappers; `vtbx1*` and `vtbx3*` compute masks and blend old results with table lookup results; `vtbx4*` builds temporary table structures before calling qtbx2 builtins.

There are no loops, dynamic dispatch, heap allocation, or persistent local static state in this chunk.

## State And Data Effects

- Pure arithmetic, conversion, comparison, shuffle, and table wrappers are side-effect-free except for the architectural effects represented by their builtins, such as saturation behavior and immediate operand constraints.
- Store wrappers mutate caller-provided memory through pointer arguments. They cast public scalar pointers to internal `__builtin_aarch64_simd_*` pointer types for builtin stores. Direct scalar stores are used for some single-lane 64-bit and polynomial cases.
- Lane-store wrappers write one extracted element from a vector to memory using `__aarch64_vget_lane_any`; the lane argument is expected to be a compile-time immediate valid for the vector width.
- Temporary structures such as `int8x16x2_t __temp` in `vtbx4_s8` and analogous unsigned/polynomial variants are automatic locals used only to marshal table operands.

## Dependencies

This chunk depends on earlier header definitions for NEON vector/scalar typedefs (`int8x8_t`, `float16x8_t`, `poly64x2_t`, structure-of-vector types, etc.), internal scalar/vector builtin pointer typedefs (`__builtin_aarch64_simd_qi`, `__builtin_aarch64_simd_hi`, `__builtin_aarch64_simd_sf`, and related forms), constants such as `__AARCH64_INT64_C`, and helper intrinsics/macros including `vget_lane_f64`, `vset_lane_f64`, `vdup_n_f16`, `vdupq_n_f16`, `vmov_n_u8`, `vreinterpret_u8_s8`, `vcombine_*`, `vtbl*`, `vbsl*`, and `__aarch64_vget_lane_any`.

It also depends on GCC's AArch64 builtin namespace: many wrappers are only thin type-appropriate aliases over `__builtin_aarch64_*` functions, with suffixes encoding vector mode and signedness. Correctness relies on those builtins enforcing lane-immediate ranges, shift-immediate ranges, target feature availability, and signed/unsigned semantics.

## Risks And Edge Cases

- The chunk starts and ends mid-sequence. Any per-file reconstruction must include the missing return type for `vnegq_s32` before line 17397 and the rest of the FP16 two-operand block after line 25981.
- Immediate operands (`const int` lanes and shifts) are passed directly to builtins. Invalid or non-constant values should be diagnosed by builtin constraints elsewhere; this chunk does not validate them.
- Endian-specific `__builtin_shuffle` masks are numerous and hand-written. A mask typo would silently change lane ordering for only big-endian or only little-endian AArch64.
- Store wrappers use pointer casts to GCC internal vector pointer types. These are intentional for builtin lowering but are sensitive to aliasing, alignment expectations, and ABI representation of public NEON typedefs.
- Several signed-to-unsigned wrappers cast operands to signed vector types before calling a builtin, relying on bit-preserving reinterpretation rather than value conversion. This is common in this header but easy to misread during refactoring.
- Scalar or one-lane vector wrappers implemented through `__a[0]`, `vget_lane_f64`, or `vset_lane_f64` must preserve the same semantics as the corresponding vector builtins, including FP exception/rounding behavior for scalar math builtins.
- The SHA and FP16 blocks alter target options locally. Missing `pop_options` in later chunks, or accidental movement of definitions across those pragmas, would expose APIs under the wrong target feature set.

## Unresolved Cross-Chunk References

- `vnegq_s32` begins before this chunk; line 17397 is its attribute line, not the function's return type.
- The FP16 target-options block that starts at lines 25494-25495 continues past line 25981. The matching `#pragma GCC pop_options` and subsequent FP16 two-operand APIs are outside this chunk.
- Helper APIs and typedefs referenced here are defined outside this chunk, especially lane access helpers, vector combine/reinterpret helpers, table lookup helpers, bit-select helpers, and all public NEON type aliases.
- The builtin declarations and target-specific semantics live in GCC internals outside `arm_neon.h`; this chunk only exposes inline wrappers around them.


### chunk_3e69867fe298_0004 lines 25982-28634

# Chunk Research: chunk_3e69867fe298_0004

Source path: `sources/gcc/gcc/config/aarch64/arm_neon.h`
Line range: 25982-28634

## Scope

This chunk is the tail of `arm_neon.h`. It begins in the middle of the ARMv8.2-A FP16 intrinsic section, closes that target-option region, then defines feature-gated AdvSIMD dot-product, SM3/SM4, SHA3/SHA512, complex-number, FP16FML, FRINT, BF16, I8MM, and polynomial-add intrinsics. It ends by undefining local helper macros and closing the header guard with `#endif`.

## APIs Exported

All exported entry points in this chunk are `__extension__ extern __inline` functions with `__always_inline__`, `__gnu_inline__`, and `__artificial__` attributes. They are intended as public ACLE/NEON intrinsic wrappers that compile down to AArch64 builtins or direct vector expressions.

- FP16 comparison and arithmetic wrappers continue at lines 25985-26322: `vcaltq_f16`, `vceq*_f16`, `vcge*_f16`, `vcgt*_f16`, `vcle*_f16`, `vclt*_f16`, fixed-point conversion forms `vcvt*_n_*_f16`, vector divide/multiply/subtract forms, min/max and minnm/maxnm forms, pairwise operations, reciprocal-step and rsqrt-step forms.
- FP16 three-operand and lane wrappers at lines 26327-26590 include `vfma*_f16`, `vfms*_f16`, scalar half-lane forms `vfmah_lane_f16`/`vfmsh_lane_f16`, lane/laneq/n scalar broadcast variants, `vmul*_lane*_f16`, and extended multiply `vmulx*_lane*_f16`.
- FP16 reductions at lines 26595-26648 expose `vmaxv_f16`, `vmaxvq_f16`, `vminv_f16`, `vminvq_f16`, `vmaxnmv_f16`, `vmaxnmvq_f16`, `vminnmv_f16`, and `vminnmvq_f16`.
- Dot-product intrinsics under `#pragma GCC target ("+nothing+dotprod")` at lines 26655-26746 expose signed and unsigned `vdot*` forms for 8-bit lanes accumulating into 32-bit vectors, including lane and laneq variants.
- SM3/SM4 intrinsics under `+sm4` at lines 26748-26813 expose `vsm3ss1q_u32`, `vsm3tt{1,2}{a,b}q_u32`, `vsm3partw{1,2}q_u32`, `vsm4eq_u32`, and `vsm4ekeyq_u32`.
- SHA3/SHA512 crypto intrinsics under `+sha3` at lines 26815-26973 expose SHA512 schedule/hash helpers, ternary boolean/vector crypto helpers `veor3q_*`, `vrax1q_u64`, `vxarq_u64`, and `vbcaxq_*` for signed and unsigned integer vector types.
- Complex-number intrinsics under `+fcma`, with nested `+fp16` for the FP16 subset, span lines 26975-27449. They expose complex add (`vcadd*`) and complex multiply-accumulate (`vcmla*`) for rotations 0, 90, 180, and 270 degrees, including lane and laneq forms for FP16, FP32, and FP64 vector shapes where supported.
- FP16FML intrinsics under `+fp16fml` at lines 27451-27638 expose widening fused multiply-add/subtract wrappers such as `vfmlal*_f16`, `vfmlsl*_f16`, low/high half selectors, and lane/laneq variants accumulating into FP32 vectors.
- FRINT-to-32/64 intrinsics under `+simd+frintts` at lines 27640-27756 expose `vrnd32{z,x}*_f32`, `vrnd32{z,x}*_f64`, `vrnd64{z,x}*_f32`, and `vrnd64{z,x}*_f64`.
- BF16 support begins by including `arm_bf16.h` at line 27758 and gating definitions under `+bf16` at lines 27760-28421. APIs include BF16 lane set/get/copy, create/combine, duplication, loads/stores for single and structure forms, lane loads/stores, BF16 dot product, BF16 matrix multiply and widening multiply-add, and BF16/FP32 conversions.
- I8MM intrinsics under `+i8mm` at lines 28423-28527 expose mixed signed/unsigned dot products `vusdot*`, `vsudot*`, and matrix multiply-accumulate `vmmlaq_s32`, `vmmlaq_u32`, `vusmmlaq_s32`.
- Polynomial add aliases at lines 28530-28575 expose `vadd_p8`, `vadd_p16`, `vadd_p64`, `vaddq_p8`, `vaddq_p16`, `vaddq_p64`, and `vaddq_p128`; each returns bitwise XOR of polynomial operands.

## Control Flow

The runtime control flow is intentionally trivial: every intrinsic body is a single return statement or a single store side effect. There are no loops, conditionals, local static variables, or dynamic dispatch. Function selection is compile-time C overload-by-name via the public intrinsic spelling and type signatures.

Compile-time control is handled with `#pragma GCC push_options`, `#pragma GCC target (...)`, and `#pragma GCC pop_options`. These regions temporarily enable specific target extensions so the intrinsic wrappers can reference their corresponding builtins even when the surrounding translation unit has different target options. The target-option regions visible here are balanced inside the chunk for dotprod, sm4, sha3, fcma, nested fp16 under fcma, fp16fml, frintts, bf16, and i8mm. The first visible `#pragma GCC pop_options` at line 26653 closes an FP16 target region that began in an earlier chunk.

Some wrappers compose local helper intrinsics rather than directly naming a builtin. Examples include lane FP16 FMA/FMS variants that call `vfma_f16`, `vfmaq_f16`, `vfms_f16`, or scalar `vfmah_f16`/`vfmsh_f16` after extracting or duplicating a lane; BF16 lane set/get/copy forms use `__aarch64_vget_lane_any` and `__aarch64_vset_lane_any`; `vld1_dup_bf16` and `vld1q_dup_bf16` load one scalar and call BF16 duplication helpers.

## State and Side Effects

Most wrappers are pure value transforms over vector arguments. Explicit memory side effects are limited to load/store intrinsics:

- BF16 load wrappers dereference `const bfloat16_t *` or pass the pointer to AArch64 load builtins.
- BF16 store wrappers write through `bfloat16_t *` or pass the pointer to AArch64 store builtins.
- Lane load/store wrappers read or write one scalar lane position, either manually through `*__src`/`*__a` or through lane load/store builtins.

There is no persistent C state. The main compile-time state is the GCC target option stack and the temporary helper macro namespace. Lines 28578-28632 undefine `__aarch64_vget_lane_any` and many `__aarch64_vdup*` helper macros so they do not leak after the public header is included.

## Dependencies

This chunk depends on type definitions and helper macros defined earlier in `arm_neon.h`, including vector typedefs such as `float16x4_t`, `uint32x4_t`, `poly128_t`, aggregate structure types like `bfloat16x4x3_t`, and helper macros/functions such as `__aarch64_vget_lane_any`, `__aarch64_vset_lane_any`, `__aarch64_vdup_lane_f16`, `__aarch64_vdupq_laneq_f16`, `vdup_n_f16`, `vdupq_n_f16`, `vget_lane_f64`, `vfmah_f16`, `vfmsh_f16`, and `vmulxh_f16`.

The wrappers depend heavily on GCC AArch64 builtins, with names encoding instruction family, element width, vector mode, signedness, and immediate/lane constraints. Examples include `__builtin_aarch64_fmax_nanv8hf`, `__builtin_aarch64_udot_prodv16qi_uuuu`, `__builtin_aarch64_crypto_sha512hqv2di_uuuu`, `__builtin_aarch64_fcmla_lane90v4sf`, `__builtin_aarch64_fmlalq_laneq_highv4sf`, `__builtin_aarch64_ld1x4v8bf`, `__builtin_aarch64_bfdot_laneqv4sf`, and `__builtin_aarch64_simd_ummlav16qi_uuuu`.

Line 27758 includes `arm_bf16.h`, so BF16 scalar/vector types and any BF16-specific declarations are external to this file segment. Some BF16 structure-load/store wrappers cast `bfloat16_t *` to `__builtin_aarch64_simd_bf *`, so they also depend on GCC's internal builtin BF16 SIMD pointer type.

## Risks and Edge Cases

- The chunk starts at a closing brace, so the first complete visible function is `vcaltq_f16`; the previous function body is owned by an earlier chunk.
- Several functions accept `const int` lane or immediate arguments that must satisfy architectural immediate ranges. This header forwards them to builtins or helper macros; diagnostics and range enforcement depend on builtin semantics and macro definitions outside this chunk.
- The target-option stack must remain balanced. A missing or reordered `push_options`/`pop_options` would expose intrinsics under the wrong feature set or affect following header contents. This chunk contains both nested and sequential target regions.
- BF16 load/store wrappers mix direct `bfloat16_t *` use with casts to `__builtin_aarch64_simd_bf *`. Incorrect type definitions, aliasing assumptions, or alignment expectations in surrounding declarations would affect these APIs.
- Direct vector arithmetic operators are used for some FP16 and polynomial wrappers (`/`, `*`, `-`, `^`). Their exact lowering and diagnostics depend on GCC vector extensions and the typedef definitions established earlier.
- Polynomial add uses XOR, including a minor formatting inconsistency in `vaddq_p16` (`__a ^__b`), but the operation is semantically the same as the neighboring wrappers.
- The final `#undef` block assumes all listed helper macros are defined earlier. If future chunks or edits introduce conditional definitions, plain `#undef` remains legal but can hide missing-helper issues until intrinsic bodies are compiled.

## Unresolved Cross-Chunk References

- The FP16 target region that is popped at line 26653 began before this chunk; earlier chunks are needed to confirm its exact `#pragma GCC push_options` and target feature string.
- `vfmah_f16`, `vfmsh_f16`, `vmulxh_f16`, `vdup_n_f16`, `vdupq_n_f16`, `vget_lane_f64`, and all `__aarch64_vdup*`/lane helper macros used here are defined earlier and must be reviewed with preceding chunks for range checking and type behavior.
- The vector typedefs, aggregate structure typedefs, `poly128_t`, `float16_t`, and the header guard opened earlier are not visible in this chunk.
- `arm_bf16.h` is included but not shown; it supplies BF16 declarations needed for lines 27760-28421.
- The final `#endif` at line 28634 closes a conditional opened earlier, presumably the main `arm_neon.h` include guard or feature gate.

