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
