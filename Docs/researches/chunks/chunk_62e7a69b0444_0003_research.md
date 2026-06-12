# Chunk Research: chunk_62e7a69b0444_0003

Source path: `sources/gcc/gcc/config/arm/arm_neon.h`
Line range: 16236-21504

## Scope

This chunk is the final contiguous slice of GCC's ARM NEON public intrinsic header. It starts in the middle of the scalar-width `vreinterpret_*` wrapper table and runs through the end of the header guard. The visible code is almost entirely `__extension__ extern __inline` functions with `__always_inline__`, `__gnu_inline__`, and `__artificial__` attributes. These wrappers expose ARM Advanced SIMD, crypto, FP16, dot-product, complex-number, I8MM, and BF16 intrinsics to C/C++ users by mapping stable ACLE-style names to GCC vector casts, `__builtin_neon_*` builtins, `__builtin_arm_crypto_*` builtins, target-specific pragma regions, and a few handwritten shuffles or helper compositions.

The chunk can be divided into these major regions:

- Lines 16236-18272 finish the reinterpret-cast intrinsic matrix for 64-bit and 128-bit vector types, including signed, unsigned, floating, polynomial, FP16, BF16, `poly64`, and `poly128` combinations. Most functions are pure C vector casts.
- Lines 18276-18496 are under `#pragma GCC target ("fpu=crypto-neon-fp-armv8")` and define `poly128` load/store helpers, `poly64` equality/test emulation, AES, SHA1, SHA256, and polynomial multiply wrappers.
- Lines 18500-19353 define FP16 arithmetic intrinsics under `#pragma GCC target ("fpu=neon-fp-armv8")` and `#if defined (__ARM_FEATURE_FP16_VECTOR_ARITHMETIC)`.
- Lines 19356-19545 define half-precision data-processing helpers under the FP16 format macros.
- Lines 19549-19642 define ARMv8.2 dot-product wrappers under `#if __ARM_ARCH >= 8` and `#pragma GCC target ("arch=armv8.2-a+dotprod")`.
- Lines 19644-19846 define FP16 fused multiply-add/subtract long wrappers under `arch=armv8.2-a+fp16fml`.
- Lines 19848-20371 define ARMv8.3 complex-number intrinsics and mixed signed/unsigned dot-product lane forms. The whole region is gated by `#if __ARM_ARCH >= 8` with an inner `arch=armv8.3-a` target, plus `+fp16` for FP16 complex forms and `arch=armv8.2-a+i8mm` for the `vusdot`/`vsudot` lane forms.
- Lines 20373-20399 define 8-bit integer matrix multiply wrappers under `arch=armv8.2-a+i8mm`.
- Lines 20401-21492 define BF16 scalar/vector construction, lane access macros, reinterpret wrappers, dot/conversion/matrix/fused operations, load/store structs, and lane load/store wrappers under `arch=armv8.2-a+bf16`.
- Lines 21494-21504 close the C++ linkage block, pragma state, `__ARM_SOFT_ABI`, and the header guard.

## APIs

All visible callable APIs are header-only inline intrinsics. They do not own out-of-line definitions; their ABI is the function signature and the lowered GCC builtin or vector operation.

The reinterpret APIs include scalar 64-bit and vector 128-bit forms:

- Scalar-width forms visible at the start include `vreinterpret_s64_*`, `vreinterpret_u64_*`, `vreinterpret_s8_*`, `vreinterpret_s16_*`, `vreinterpret_s32_*`, `vreinterpret_u8_*`, `vreinterpret_u16_*`, and `vreinterpret_u32_*` over 64-bit NEON vector storage.
- Vector-width forms include `vreinterpretq_p8_*`, `vreinterpretq_p16_*`, `vreinterpretq_f16_*`, `vreinterpretq_f32_*`, `vreinterpretq_p64_*`, `vreinterpretq_p128_*`, `vreinterpretq_s64_*`, `vreinterpretq_u64_*`, `vreinterpretq_s8_*`, `vreinterpretq_s16_*`, `vreinterpretq_s32_*`, `vreinterpretq_u8_*`, `vreinterpretq_u16_*`, and `vreinterpretq_u32_*`.
- Crypto-polynomial reinterpret functions involving `poly64x1_t`, `poly64x2_t`, and `poly128_t` are wrapped in `fpu=crypto-neon-fp-armv8` pragma regions. FP16 variants are further gated by `__ARM_FP16_FORMAT_IEEE` or `__ARM_FP16_FORMAT_ALTERNATIVE`.
- BF16 reinterpret coverage is added later for `bfloat16x4_t` and `bfloat16x8_t` to and from integer, floating, and polynomial vector types.

The crypto and polynomial APIs expose:

- `vldrq_p128` and `vstrq_p128` for loading/storing `poly128_t`, with explicit big-endian lane swapping.
- `vceq_p64`, `vceqz_p64`, `vceqq_p64`, `vceqzq_p64`, and `vtst_p64`. These are not direct single-instruction wrappers; they emulate missing `poly64` comparisons/tests through reinterpretation to `uint32`, per-half operations, and pairwise reductions.
- AES wrappers `vaeseq_u8`, `vaesdq_u8`, `vaesmcq_u8`, and `vaesimcq_u8`.
- SHA wrappers `vsha1h_u32`, `vsha1cq_u32`, `vsha1pq_u32`, `vsha1mq_u32`, `vsha1su0q_u32`, `vsha1su1q_u32`, `vsha256hq_u32`, `vsha256h2q_u32`, `vsha256su0q_u32`, and `vsha256su1q_u32`.
- Polynomial multiply wrappers `vmull_p64` and `vmull_high_p64`, both lowering to `__builtin_arm_crypto_vmullp64` after extracting/casting lanes.

The FP16 arithmetic APIs cover absolute difference, absolute value, add/subtract, comparisons, integer conversion, rounding-mode conversion, FMA/FMS, min/max and minnm/maxnm, multiply, negation, pairwise add/min/max, reciprocal and reciprocal-square-root estimate/step, and rounding: `vabd*_f16`, `vabs*_f16`, `vadd*_f16`, `vcage*`, `vcagt*`, `vcale*`, `vcalt*`, `vceq*`, `vcge*`, `vcgt*`, `vcle*`, `vclt*`, `vcvt*`, `vfma*`, `vfms*`, `vmax*`, `vmin*`, `vmul*`, `vneg*`, `vpadd_f16`, `vpmax_f16`, `vpmin_f16`, `vrecpe*`, `vrecps*`, `vrnd*`, `vrsqrte*`, `vrsqrts*`, and `vsub*`. Some arithmetic and comparison functions use direct vector operators when `__FAST_MATH__` is defined and builtins otherwise.

The half-precision data-processing APIs include `vbsl*_f16`, duplication and move aliases (`vdup*_f16`, `vmov*_f16`), extraction/extension (`vext*_f16`), reversal (`vrev64*_f16`), and structured shuffles (`vtrn*_f16`, `vuzp*_f16`, `vzip*_f16`). The structured shuffles return `float16x4x2_t` or `float16x8x2_t` structs and have separate `__ARM_BIG_ENDIAN` shuffle masks.

The dot-product and matrix APIs include unsigned/signed dot products (`vdot_*`, `vdotq_*`, lane and laneq forms), mixed signed/unsigned dot products (`vusdot*`, `vsudot*`), and I8MM matrix multiply accumulate wrappers (`vmmlaq_s32`, `vmmlaq_u32`, `vusmmlaq_s32`). These lower to `udot`, `sdot`, `usdot`, `sudot`, `smmla`, `ummla`, and `usmmla` builtins.

The FP16 FML APIs include low/high long multiply-add and multiply-subtract variants from half to single precision: `vfmlal_*`, `vfmlsl_*`, `vfmlalq_*`, and `vfmlslq_*`, with scalar lane, vector lane, and laneq forms. Lane variants explicitly call `__builtin_arm_lane_check` before lowering to the builtin.

The complex-number APIs include FP16 and FP32 complex add and complex multiply-accumulate with rotations 0, 90, 180, and 270 degrees, plus lane/laneq variants: `vcadd_rot*`, `vcmla*`, and `vcmlaq*` families. The `rot270` add wrappers visibly lower to the same `vcadd90` builtin name as the `rot90` wrappers, which may reflect the backend builtin convention but is a cross-check point for the merged report.

The BF16 APIs include:

- Construction and lane helpers: `vcreate_bf16`, `vdup_n_bf16`, `vdupq_n_bf16`, `vdup_lane_bf16`, `vdupq_lane_bf16`, macros `vset_lane_bf16`, `vsetq_lane_bf16`, `vget_lane_bf16`, `vgetq_lane_bf16`, `vdup_laneq_bf16`, `vdupq_laneq_bf16`, `vduph_lane_bf16`, `vduph_laneq_bf16`, `vget_high_bf16`, `vget_low_bf16`, and `vcombine_bf16`.
- Reinterpret wrappers between BF16 vectors and integer, float32, polynomial, FP16, `poly64`, and `poly128` vector types.
- BF16 arithmetic/conversion wrappers: `vbfdot*`, `vcvt_f32_bf16`, `vcvtq_low_f32_bf16`, `vcvtq_high_f32_bf16`, `vcvt_bf16_f32`, `vcvtq_low_bf16_f32`, `vcvtq_high_bf16_f32`, `vbfmmlaq_f32`, `vbfmlalbq_f32`, `vbfmlaltq_f32`, and lane/laneq fused forms.
- Aggregate typedefs `bfloat16x4x2_t`, `bfloat16x8x2_t`, `bfloat16x4x3_t`, `bfloat16x8x3_t`, `bfloat16x4x4_t`, and `bfloat16x8x4_t`.
- BF16 load/store APIs: `vst1*_bf16`, `vst2*_bf16`, `vst3*_bf16`, `vst4*_bf16`, `vld1*_bf16`, `vld2*_bf16`, `vld3*_bf16`, `vld4*_bf16`, duplicate-load forms, lane-load forms, and lane-store forms.

## Control Flow

The runtime control flow inside nearly every wrapper is a single return statement. Most wrappers either cast a vector value to another vector type, invoke a single GCC builtin, or call a short existing helper such as `vdup_n_f16`, `vgetq_lane_bf16`, `vget_high_p64`, or `vcombine_u64`.

The visible conditional flow is mostly compile-time:

- `#if defined (__ARM_FP16_FORMAT_IEEE) || defined (__ARM_FP16_FORMAT_ALTERNATIVE)` controls exposure of FP16-typed reinterpret and data-processing APIs.
- `#if defined (__ARM_FEATURE_FP16_VECTOR_ARITHMETIC)` controls the FP16 arithmetic block under `fpu=neon-fp-armv8`.
- `#if __ARM_ARCH >= 8` controls dot-product and complex-number extension blocks.
- `#ifdef __FAST_MATH__` chooses direct vector operators for selected FP16 add, subtract, multiply, and comparison operations; otherwise the wrappers use specific builtins.
- `#ifdef __ARM_BIG_ENDIAN` selects alternate lane order for `vldrq_p128`, `vstrq_p128`, and FP16 shuffle helpers.
- Repeated `#pragma GCC push_options`, `#pragma GCC target (...)`, and `#pragma GCC pop_options` brackets temporarily enable instruction-set features for declarations in that region without permanently changing the surrounding header target state.

The few nontrivial runtime flows are local and deterministic:

- `vldrq_p128` on big-endian targets loads two `poly64_t` halves with `vld1_p64`, swaps them through `vcombine_p64`, and reinterprets the result to `poly128_t`; little-endian targets use `vld1q_p64` directly.
- `vstrq_p128` reverses that big-endian mapping by reinterpreting to `poly64x2_t`, extracting high/low halves, recombining them in storage order, and calling `vst1q_p64`.
- `vceq_p64` reinterprets two `poly64x1_t` values to `uint32x2_t`, compares 32-bit halves, reduces the pair with `vpmin_u32`, and reinterprets the single-lane result to `uint64x1_t`. `vceqq_p64` applies `vceq_p64` separately to high and low lanes and combines results.
- `vtst_p64` is analogous to `vceq_p64` but uses `vtst_u32` and `vpmax_u32` so any matching tested bit across the two halves produces an all-ones 64-bit result.
- BF16 aggregate load/store wrappers use local anonymous unions to convert between public aggregate structs and GCC internal vector tuple types such as `__builtin_neon_ti`, `__builtin_neon_ei`, `__builtin_neon_oi`, `__builtin_neon_ci`, and `__builtin_neon_xi`.
- BF16 lane macros evaluate input expression arguments into temporaries, call `__builtin_arm_lane_check`, access the architecture-adjusted index through `__arm_lane` or `__arm_laneq`, and return the modified vector or extracted scalar from a GNU statement expression.

## State And Invariants

There is no persistent mutable state. The chunk's state is compile-time state: target feature options, macro guards, vector type definitions established earlier in the file, and emitted inline intrinsic definitions.

Important invariants visible in this chunk:

- The wrapper attribute triplet is consistent for public inline functions: `__always_inline__`, `__gnu_inline__`, and `__artificial__`. This keeps the header API inlined and debug-attributed as compiler-provided code.
- Reinterpret wrappers preserve the bit pattern and vector width; they do not perform numeric conversion. Their only semantic action is a C vector cast.
- Target feature pragmas are balanced within the chunk. Crypto, FP16 arithmetic, FP16 FML, complex, I8MM, and BF16 blocks all restore previous options with `#pragma GCC pop_options`.
- Public BF16 tuple structs store only `val[N]` arrays of BF16 vectors and mirror the aggregate shapes used by other NEON tuple types elsewhere in the header.
- Lane-index APIs rely on `const int` operands and either call lane-check builtins directly or pass the index to a GCC builtin expected to enforce immediate/lane constraints. BF16 macros explicitly adjust lane numbering through `__arm_lane` and `__arm_laneq`.
- Big-endian handling is explicit only where lane order matters for memory layout or shuffle results. Pure reinterpret casts have no endian branch.
- The end of the chunk closes `extern "C"` for C++, restores an outer pragma option stack, closes an enclosing feature/header conditional, undefines `__ARM_SOFT_ABI`, and closes the file's final header guard.

## Dependencies

This chunk depends on declarations and macros from earlier chunks of the same header:

- NEON scalar/vector typedefs such as `int8x8_t`, `uint8x16_t`, `float16x4_t`, `float16x8_t`, `float32x4_t`, `poly64x2_t`, `poly128_t`, `bfloat16_t`, `bfloat16x4_t`, and `bfloat16x8_t`.
- Aggregate FP16 tuple typedefs such as `float16x4x2_t` and `float16x8x2_t`.
- Helper macros/functions such as `__arm_lane`, `__arm_laneq`, `vget_high_p64`, `vget_low_p64`, `vcombine_p64`, `vcombine_u64`, `vld1_p64`, `vld1q_p64`, `vst1q_p64`, `vdup_n_u32`, `vdupq_n_u32`, `vceq_u32`, `vtst_u32`, `vpmin_u32`, `vpmax_u32`, and multiple reinterpret helpers used by crypto emulation.
- GCC-only constructs: vector casts, vector comparison operators, compound vector literals, `__builtin_shuffle`, GNU statement expressions, anonymous unions, `__extension__`, and target option pragmas.
- ARM backend builtin names in the `__builtin_arm_crypto_*`, `__builtin_neon_*`, and `__builtin_arm_lane_check` families. Correctness depends on those builtins accepting the exact public vector types or internal tuple types used here.
- Architecture feature macros from the compiler configuration, especially `__ARM_FP16_FORMAT_IEEE`, `__ARM_FP16_FORMAT_ALTERNATIVE`, `__ARM_FEATURE_FP16_VECTOR_ARITHMETIC`, `__ARM_ARCH`, `__ARM_BIG_ENDIAN`, and `__FAST_MATH__`.

## Risks And Edge Cases

Because this is a public compiler header, the main risks are ABI/API exposure mismatches rather than local algorithmic bugs. A missing or wrongly gated wrapper changes which intrinsics users can compile for a target feature. A wrongly scoped pragma can expose a builtin under the wrong ISA option or leak target options to later declarations.

The line range starts mid-declaration. The preceding chunk likely contains the `__extension__ extern __inline int64x1_t` line for `vreinterpret_s64_s8`; this chunk begins at the attribute line. Any merged per-file report should not treat line 16236 as the beginning of a logical API family.

The reinterpret matrix is repetitive and error-prone. Risks include missing symmetric source/target combinations, using a wrong vector width, or placing `poly64`/`poly128` variants outside the required crypto target block. The BF16 reinterpret matrix repeats the same risk for a newer type family.

Endian-specific code is concentrated in `vldrq_p128`, `vstrq_p128`, and FP16 shuffle tuple helpers. Incorrect lane masks or high/low ordering would compile cleanly but produce reversed tuple elements or different memory layout on big-endian ARM targets.

The emulated `vceq_p64` and `vtst_p64` algorithms depend on the pairwise min/max reduction semantics and on all-ones/all-zero comparison masks. These helpers should stay synchronized with comments and tests because they intentionally do not map to one direct instruction.

`__FAST_MATH__` changes selected FP16 wrappers from exact builtins to vector operators. That can affect NaN, signed zero, and exception behavior compared with strict floating-point lowering. This is deliberate but should be called out in any behavioral summary of FP16 intrinsics.

Lane indices are immediate-like parameters. Some wrappers perform visible `__builtin_arm_lane_check`, but many lane wrappers pass `__index` directly to builtins. Any consumer or refactor must preserve compile-time lane validation, range, and endian-adjusted lane numbering for BF16 macros.

The complex add `rot270` wrappers visibly call `vcadd90` builtins for both FP16 and FP32 forms. This may be the intended builtin naming convention, but it is unusual enough to require verification against backend builtin semantics before flagging as a defect.

BF16 load/store tuple wrappers rely on anonymous union punning between public structs and internal tuple vector modes. That coupling is fragile: changes to struct layout, internal tuple modes, or builtin signatures can break these wrappers while leaving simple scalar BF16 wrappers unaffected.

The final preprocessor cleanup is part of the header contract. Dropping `#undef __ARM_SOFT_ABI` or misbalancing the closing `#endif`s would leak implementation macros or break inclusion of this header in C++/C translation units.

## Unresolved Cross-Chunk References

The start of `vreinterpret_s64_s8` is outside this chunk, including its return type and `__extension__ extern __inline` declaration line. The preceding chunk must be merged to reconstruct that function exactly.

Most type definitions and helper macros used here are defined earlier in `arm_neon.h`. This chunk cannot independently explain `__arm_lane`, `__arm_laneq`, tuple structs for non-BF16 vector types, base NEON vector typedefs, or earlier reinterpret helpers.

The outer `#pragma GCC push_options`, C++ `extern "C"` opening, main header guard, and the conditional closed at line 21500 were opened before this chunk. The final report should pair these closings with their openings from earlier chunks.

The `#endif` at line 20371 closes the ARMv8 complex/dot-product region opened in this chunk, but that region also contains nested target scopes whose rationale should be reconciled with surrounding feature-gating conventions from earlier and adjacent ARM NEON header sections.

The correctness of all builtin names and target strings is ultimately tied to GCC's ARM backend definitions and tests outside this header, such as builtin registration, target feature handling, and ACLE conformance tests. This chunk exposes those dependencies but does not contain the backend implementations.

The file ends in this chunk, so there is no next chunk for this source file. Any final per-file merged report should synthesize this chunk with earlier chunks before drawing whole-header conclusions about exported intrinsic coverage.
