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
