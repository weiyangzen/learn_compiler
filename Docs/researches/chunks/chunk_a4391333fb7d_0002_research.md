# Chunk Research: chunk_a4391333fb7d_0002

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/neon/generated.rs`
Line range: 6252-12286

## Scope and Boundary Notes

This chunk is a generated AArch64 NEON intrinsic slice. It starts in the attribute block for `vcvth_f16_s16` and ends inside the body of `vmaxvq_f32`; the complete `vmaxvq_f32` closing lines and the following maximum-reduction family continue just after this chunk. Most items are one-function wrappers that either lower directly to LLVM AArch64 intrinsics through `unsafe extern "unadjusted"` declarations, compose other NEON wrappers, or use portable SIMD compiler intrinsics/macros such as `simd_shuffle!`, `simd_div`, `simd_fma`, `simd_neg`, `simd_insert!`, `transmute`, and `crate::ptr::read_unaligned`.

## APIs Covered

The visible public APIs are all `pub fn` or `pub unsafe fn` intrinsic wrappers with generated documentation, target-feature annotations, stability attributes, and test-only `assert_instr` expectations.

- Lines 6252-6564 cover scalar FP16 conversion APIs: `vcvth_f16_{s16,s32,s64,u16,u32,u64}`, fixed-point const-generic `vcvth_n_*` conversions between integer and `f16`, and scalar `f16` to signed/unsigned integer conversions. Some simple conversions use Rust `as`; scaled fixed-point variants call LLVM `vcvtfx{s,u}2fp` or `vcvtfp2fx{s,u}` intrinsics.
- Lines 6574-7643 cover vector and scalar float-to-integer conversion APIs for rounding toward minus infinity (`vcvtm*`), nearest/ties-even (`vcvtn*`), and plus infinity (`vcvtp*`) across FP16, FP32, and FP64 forms. FP16 scalar APIs are unstable under `stdarch_neon_f16`; vector FP16 forms are stable under `stdarch_neon_fp16`; FP32/FP64 NEON forms are stable since `1.59.0`.
- Lines 7659-7882 cover scalar fixed-point conversions for FP32/FP64 (`vcvts_*`, `vcvtd_*`) and narrowing conversion to lower precision with rounding to odd (`vcvtx_*`).
- Lines 7892-7948 cover `vdiv*` division wrappers for FP16, FP32, FP64 vectors and scalar `vdivh_f16`.
- Lines 7958-8389 cover duplicate/extract-lane helpers: `vdup*_lane*`, `vdupq*_lane*`, `vdupb_*`, `vduph_*`, `vdups_*`, and `vdupd_*`. Many are scalar extract aliases implemented through `vget_lane_*`/`vgetq_lane_*`; q-lane forms use endian-specific `simd_shuffle!`.
- Lines 8399-8511 cover SHA3 `veor3q_*` three-way XOR wrappers for signed and unsigned 8/16/32/64-bit vectors, requiring `neon,sha3`.
- Lines 8529-8570 cover `vextq_f64` and `vextq_p64` vector extraction from two 128-bit vectors, with endian-specific shuffle implementations.
- Lines 8585-9846 cover fused multiply-add/subtract families: `vfma*`, `vfmaq*`, scalar `vfma{s,d,h}*`, FP16 widening FMLAL/FMLSL low/high forms, lane and laneq variants, and `vfms*` subtract forms. FP16 long forms require `neon,fp16` plus `fhm` outside `target_arch = "arm"`.
- Lines 9856-9915 cover `vget_high_f64`, `vget_low_f64`, and `vgetq_lane_f64`, implemented with endian-aware shuffles/extracts.
- Lines 9931-11302 cover unsafe load APIs: `vld1*` simple loads for FP, integer, and polynomial vector types; `vld1*_x{2,3,4}` tuple loads; `vld2*`, `vld3*`, and `vld4*` duplicate, lane, and q-load forms for visible FP64/S64/U64/P64 and some q S8/U8/P8 lane forms. Implementations mix `read_unaligned`, LLVM `ld*r`/`ld*lane`/`ld*` intrinsics, `deinterleaving_load!`, and type-punning wrappers via `transmute`.
- Lines 11315-11409 cover unsafe RCpc acquire lane loads `vldap1*` for 64-bit integer, unsigned, float, and polynomial types. These require `neon,rcpc3`, `target_has_atomic = "64"`, and are unstable under `stdarch_neon_feat_lrcpc3`.
- Lines 11422-12042 cover unstable LUT intrinsics `vluti2*` and `vluti4q*` for 2-bit and 4-bit table lookup, using either direct LLVM `vluti*` intrinsics for signed base forms or `transmute` aliases for unsigned, polynomial, and FP16 views.
- Lines 12052-12286 begin maximum APIs: vector max `vmax_f64`, `vmaxq_f64`, scalar `vmaxh_f16`; maximum-number `vmaxnm*`; horizontal maximum-number reductions `vmaxnmv*`/`vmaxnmvq*`; and horizontal max `vmaxv_f16`, `vmaxvq_f16`, `vmaxv_f32`, and partially visible `vmaxvq_f32`.

## Control Flow

There is no dynamic branching or shared runtime dispatcher in this chunk. Control flow is local and inlined:

- Direct cast wrappers return `a as T` or scalar arithmetic such as `a / b`.
- Direct intrinsic wrappers declare a local `unsafe extern "unadjusted"` function with an LLVM `link_name`, then immediately call it in an unsafe block.
- Composition wrappers validate const-generic lane or scale arguments with `static_assert!` or `static_assert_uimm_bits!`, extract or duplicate lanes with existing wrappers, then call a base intrinsic wrapper.
- Big-endian variants reorder vectors before and after LLVM calls or shuffles to preserve source-level lane semantics. Little-endian variants usually call the LLVM intrinsic directly or use a single `simd_shuffle!`.
- Unsafe load wrappers assume caller-provided pointer validity and either read unaligned memory as a vector/tuple type, call an LLVM load intrinsic, or reinterpret another load wrapper's result.
- RCpc acquire lane loads build an `AtomicI64` from the raw pointer, perform an acquire load, then insert the loaded scalar into the requested lane.

## State and Invariants

The chunk defines no persistent state. Important invariants are compile-time and type-level:

- `#[target_feature]` gates each wrapper to the required CPU feature set: mostly `neon`, with `fp16`, `sha3`, `aes`, `fhm`, `rcpc3`, or `lut` where required.
- `#[cfg(not(target_arch = "arm64ec"))]` excludes many FP16 scalar/vector wrappers from Arm64EC.
- `#[cfg(target_endian = "...")]` creates separate implementations for lane-sensitive operations on little- and big-endian targets.
- Const-generic immediates are constrained before use. Examples include fixed-point scale ranges such as `N >= 1 && N <= 16/32/64`, lane width checks with `static_assert_uimm_bits!`, and singleton-lane checks like `LANE == 0`.
- Tuple load wrappers rely on tuple vector structs such as `float64x2x4_t` exposing `.0`, `.1`, `.2`, and `.3` fields in the same generated module/type definitions outside this chunk.

## Dependencies

Internal dependencies visible in this chunk include:

- Vector/scalar type aliases and tuple structs: `float16x*_t`, `float32x*_t`, `float64x*_t`, `int*`, `uint*`, `poly*`, and scalar polynomial aliases `p8`, `p16`, `p64`.
- Local NEON helpers defined in this file outside or inside the range: `vget_lane_*`, `vgetq_lane_*`, `vdup_n_*`, `vdupq_n_*`, `vdup_lane_f16`, `vdup_laneq_f16`, `vdupq_lane_f16`, `vdupq_laneq_f16`, `vcombine_f32`, `vdup_n_f64`, `vdupq_n_f64`, base `vfma_f16`/`vfmaq_f16`/`vfma_f32`/`vfmaq_f32`, and base `vfms_f16`/`vfmsq_f16`/`vfms_f32`/`vfmsq_f32`.
- Compiler/SIMD macros and intrinsics: `simd_shuffle!`, `simd_div`, `simd_fma`, `simd_neg`, `simd_insert!`, `transmute`, `static_assert!`, `static_assert_uimm_bits!`, and `crate::core_arch::macros::deinterleaving_load!`.
- Standard/core APIs: `crate::ptr::read_unaligned`, `crate::sync::atomic::AtomicI64::from_ptr`, and `crate::sync::atomic::Ordering::Acquire`.
- LLVM AArch64 intrinsics referenced by link name, including `llvm.aarch64.neon.fcvt*`, `vcvtfx*`, `fmax*`, `fmlal*`, `fmlsl*`, `ld*r`, `ld*lane`, `vluti*`, and `llvm.aarch64.crypto.eor3*`.

## Risks and Correctness Concerns

- Unsafe FFI signatures must exactly match LLVM intrinsic ABI expectations. A mismatch in vector type, lane immediate type, pointer type, or return tuple struct would be a miscompile risk.
- Many APIs use `transmute` to alias signed implementations for unsigned, polynomial, or floating-point views. This is concise but depends on identical layout for the source and destination vector/tuple types.
- Pointer-taking loads are declared `unsafe` but their generated safety docs only say "Neon intrinsic unsafe"; callers must still satisfy validity, alignment/size where required by the hardware intrinsic, aliasing, atomic provenance for `vldap1*`, and memory initialization requirements.
- `read_unaligned(ptr.cast())` tuple/vector loads depend on Rust layout compatibility with the intended NEON register tuple. This is especially important for `vld1*_xN` and non-interleaving `vld{2,3,4}_f64` helpers.
- Endian-specific implementations are easy to regress because they manually reverse inputs and outputs around shuffles or LLVM calls. The chunk includes multiple duplicate function names under mutually exclusive endian cfgs.
- FP conversion semantics differ by rounding mode and NaN/saturation behavior. Wrappers implemented with Rust `as` must continue to match the intended instruction/asserted lowering semantics for the stabilized Rust version and target.
- Test expectations use `cfg_attr(test, assert_instr(...))`; some have endian or target-env exclusions. Missing tests on excluded configurations may hide differences in generated code.
- The LUT and RCpc APIs are unstable (`issue = "138050"` and `issue = "none"` respectively), so their ABI, feature naming, and instruction expectations are more likely to change.

## Unresolved Cross-Chunk References

- The opening attributes for `vcvth_f16_s16` begin before line 6252, so complete documentation/stability context for the first item is partly in the previous chunk.
- Base helpers and many composed targets are outside this range, including `vfma_f16`, `vfmaq_f16`, `vfma_f32`, `vfmaq_f32`, `vfms_f16`, `vfmsq_f16`, `vfms_f32`, `vfmsq_f32`, `vdup_n_*`, `vdupq_n_*`, `vget_lane_*`, and most type definitions.
- The `vmaxvq_f32` function begins in this chunk but its closing body is after line 12286; subsequent max APIs such as `vmaxvq_f64` and integer horizontal max reductions continue in the next chunk.
- The generated-file machinery that produces these wrappers, the tuple vector type layout definitions, and the `assert_instr` test harness are outside this chunk and should be checked at merged-file or adjacent-chunk level.
