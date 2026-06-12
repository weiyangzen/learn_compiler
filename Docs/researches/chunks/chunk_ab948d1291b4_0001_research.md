# Chunk Research: chunk_ab948d1291b4_0001

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/neon/generated.rs`
Line range: 1-6251

## Scope

This chunk is the opening portion of the generated AArch64 NEON intrinsic surface in Rust `core_arch`. The file starts with a generator warning and regeneration command, allows `improper_ctypes`, conditionally imports `stdarch_test::assert_instr` for tests, and then imports the surrounding NEON module with `use super::*`.

The visible body consists almost entirely of public intrinsic wrapper functions. Each wrapper documents the matching Arm intrinsic, declares required target features, applies stability attributes, optionally declares an LLVM intrinsic through `unsafe extern "unadjusted"` with a `link_name`, and returns either that intrinsic result or a composition of lower-level SIMD helpers from the parent module.

## APIs Defined In This Chunk

### CRC and JavaScript conversion helpers

- `__crc32cd` and `__crc32d` expose 64-bit CRC32-C and CRC32 checksum rounds behind `#[target_feature(enable = "crc")]`, linking to `llvm.aarch64.crc32cx` and `llvm.aarch64.crc32x`.
- `__jcvt` exposes JavaScript floating conversion behind `#[target_feature(enable = "jsconv")]`, linking to `llvm.aarch64.fjcvtzs`.

### Absolute difference, absolute value, and add reductions

- `vabal_high_*` and `vabdl_high_*` implement high-half absolute difference accumulate/long forms for signed and unsigned 8/16/32-bit vectors. These are mostly composed from `vget_high_*`, `vabd_*`, `simd_cast`, and `simd_add`.
- `vabd_f64`, `vabdq_f64`, `vabdd_f64`, `vabds_f32`, and `vabdh_f16` expose floating absolute difference. Vector f64 forms call LLVM `fabd` intrinsics; scalar wrappers duplicate inputs into vectors and extract lane 0.
- `vabs_f64`, `vabsq_f64`, `vabs_s64`, `vabsq_s64`, and `vabsd_s64` provide absolute value. Floating forms use `simd_fabs`; vector i64 forms manually compute `neg`, compare, and `simd_select`; scalar i64 links to `llvm.aarch64.neon.abs.i64`.
- `vaddd_s64` and `vaddd_u64` are scalar wrapping additions.
- `vaddlv*` and `vaddv*` functions expose signed, unsigned, and floating add-across-vector reductions. Some call LLVM `saddlv`, `uaddlv`, or `faddv` intrinsics; others use `simd_reduce_add_ordered` and explicit casts for smaller scalar return widths.

### FAMINMAX and SHA3 bit operations

- `vamax*` and `vamin*` cover floating absolute maximum/minimum for f16/f32/f64 vector widths behind `#[target_feature(enable = "neon,faminmax")]` and the unstable `faminmax` feature, linking to LLVM `famax`/`famin` intrinsics.
- `vbcaxq_*` covers SHA3 bit clear and exclusive-or for signed and unsigned 8/16/32/64-bit 128-bit vectors behind `#[target_feature(enable = "neon,sha3")]`, with separate signed and unsigned LLVM crypto link names.

### FCMA complex add and multiply accumulate

- `vcadd_rot90*` and `vcadd_rot270*` expose floating complex add for f16, f32, and f64 vector widths. f16 variants require `neon,fp16` plus `fcma` except on ARM-specific cfg handling, and are excluded on `arm64ec`.
- `vcmla*`, `vcmlaq*`, and rotated variants for `rot90`, `rot180`, and `rot270` expose floating complex multiply-accumulate for f16/f32/f64 vector widths.
- Lane and laneq variants such as `vcmla_lane_f16`, `vcmlaq_lane_f16`, `vcmla_laneq_f32`, and their rotated forms use const generic lane parameters, validate them with `static_assert!` or `static_assert_uimm_bits!`, reinterpret complex element groups as u32/u64 lanes, duplicate the selected lane, reinterpret back to floating vectors, and then call the base `vcmla*` operation.
- Little-endian FCMA wrappers call the LLVM intrinsic directly. Big-endian alternatives reverse vector lane order with `simd_shuffle!` before and after the intrinsic call so that Rust lane semantics match Arm intrinsic behavior.

### Comparisons

- Absolute floating compare families `vcage*`, `vcagt*`, `vcale*`, and `vcalt*` return unsigned mask vectors or scalar integer masks. Greater/equal and greater-than forms link to LLVM `facge`/`facgt`; less/equal and less-than wrappers often swap arguments and call the greater form.
- Equality families `vceq*`, `vceqz*`, and scalar `vceqd*`/`vceqs*` cover f16/f32/f64, signed/unsigned integer, and polynomial 64-bit vectors. Many vector forms use `simd_eq`; zero forms construct typed zero vectors and `transmute` them to the public vector alias before comparing.
- Greater/equal, greater-than, less/equal, less-than, and zero-comparison families `vcge*`, `vcgez*`, `vcgt*`, `vcgtz*`, `vcle*`, `vclez*`, `vclt*`, and `vcltz*` return unsigned mask vectors or scalar masks. They use `simd_ge`, `simd_gt`, `simd_le`, or `simd_lt`, with scalar wrappers duplicating inputs into vectors or transmuting scalar integer values through one-lane vector forms.

### Lane insertion and vector construction

- `vcombine_f64` joins two `float64x1_t` values into `float64x2_t`; the big-endian version shuffles the result back into logical lane order.
- `vcopy_lane_*`, `vcopy_laneq_*`, `vcopyq_lane_*`, and `vcopyq_laneq_*` cover lane insertion among same-width, narrow-to-wide, and wide-to-wide vectors for f32/f64, signed and unsigned integers, and polynomial types. They validate const lane indexes, then compose `vget*_lane_*` and `vset*_lane_*` helpers. Some 64-bit one-lane forms are no-ops after validating lane 0; selected p64 wide forms use `simd_extract!` and `simd_insert!` with endian-specific shuffles.
- `vcreate_f64` reinterprets a `u64` bit pattern as a one-lane f64 vector.

### Conversions

- `vcvt_f32_f64`, `vcvt_f64_f32`, `vcvt_f64_s64`, `vcvtq_f64_s64`, `vcvt_f64_u64`, and `vcvtq_f64_u64` are vector type conversions mostly implemented by `simd_cast`.
- `vcvt_high_f16_f32`, `vcvt_high_f32_f16`, `vcvt_high_f32_f64`, and `vcvt_high_f64_f32` convert the high half of a source vector or combine a lower-half input with converted high lanes.
- Fixed-point conversion families `vcvt_n_*` use const generic scale `N`, validate `1 <= N <= 64`, and call LLVM fixed-point conversion intrinsics such as `vcvtfxs2fp`, `vcvtfxu2fp`, `vcvtfp2fxs`, and `vcvtfp2fxu`.
- Saturating float-to-integer conversions `vcvt_s64_f64`, `vcvtq_s64_f64`, `vcvt_u64_f64`, and `vcvtq_u64_f64` link to LLVM `fptosi.sat` and `fptoui.sat` intrinsics.
- Rounding-to-nearest-away conversions `vcvta_*` cover vector f16/f32/f64 to signed and unsigned integer vectors, and scalar `vcvtah_*`, `vcvtas_*`, and `vcvtad_*` cover f16/f32/f64 to integer scalars.
- The chunk ends after `vcvts_f32_s32` and begins the attributes for `vcvth_f16_s16`; the full `vcvth_f16_s16` body continues past the requested range.

## Control Flow

Control flow is intentionally shallow. Each public function is a leaf wrapper except where it delegates to a helper intrinsic wrapper in the same module. The dominant patterns are:

- Direct LLVM intrinsic call: define a private extern function with a target-dependent `link_name`, call it once in an unsafe block, and return its result.
- Helper composition: build a result from existing public helpers such as `vget_high_*`, `vdup_n_*`, `vget_lane_*`, `vset_lane_*`, `vreinterpret*`, and `vdup*_lane*`.
- SIMD primitive composition: use compiler SIMD operations including `simd_cast`, `simd_add`, `simd_fabs`, `simd_neg`, `simd_select`, `simd_reduce_add_ordered`, comparisons, `simd_shuffle!`, `simd_extract!`, and `simd_insert!`.
- Compile-time dispatch by `cfg(target_endian)`: several public names are defined twice with mutually exclusive little-endian and big-endian cfgs.
- Compile-time validation of immediate operands: const generic lane indexes and fixed-point scale parameters are checked with `static_assert!` or `static_assert_uimm_bits!` before code generation.

There is no runtime branching or mutable shared control state in this chunk.

## State And Invariants

- The file is generated from `crates/stdarch-gen-arm/spec/`; local hand edits would be overwritten and should be made in the generator/spec source.
- All functions are `pub fn` intrinsic APIs and most are `#[inline]`.
- Safety-sensitive implementation details are contained inside safe public wrappers. The wrappers rely on correct target feature gating, vector ABI layout, and LLVM intrinsic signatures.
- Target feature attributes are part of the API contract: `crc`, `jsconv`, `neon`, `fp16`, `fcma`, `sha3`, and `faminmax` appear in this chunk.
- Stability attributes split the surface among stable `neon_intrinsics`, `stdarch_aarch64_crc32`, `stdarch_aarch64_jscvt`, `stdarch_neon_sha3`, `stdarch_neon_fp16`, and unstable `stdarch_neon_f16`, `stdarch_neon_fcma`, and `faminmax`.
- `#[cfg(not(target_arch = "arm64ec"))]` excludes several f16 and FCMA APIs on ARM64EC.
- Immediate lane invariants are encoded in const generic assertions. Invalid lane constants are intended to fail at compile time rather than produce runtime checks.
- Big-endian variants preserve logical lane ordering by explicit shuffles around operations whose LLVM intrinsic semantics are expressed in physical lane order.

## Dependencies

- Parent module imports through `use super::*` supply vector type aliases (`int8x16_t`, `float64x2_t`, `poly64x2_t`, etc.), scalar aliases such as `f16`, helper intrinsics such as `vget_lane_*`, `vdup_n_*`, `vset_lane_*`, `vreinterpret*`, and assertion macros.
- Rust compiler SIMD intrinsics/macros used here include `simd_cast`, `simd_add`, `simd_fabs`, `simd_neg`, `simd_ge`, `simd_gt`, `simd_le`, `simd_lt`, `simd_eq`, `simd_select`, `simd_reduce_add_ordered`, `simd_shuffle!`, `simd_extract!`, `simd_insert!`, and `transmute`.
- LLVM AArch64 intrinsic symbols are linked with `link_name` under `any(target_arch = "aarch64", target_arch = "arm64ec")`. The signatures must match LLVM expectations exactly.
- Test builds depend on `stdarch_test::assert_instr` and expected instruction mnemonics such as `crc32cx`, `fjcvtzs`, `sabal2`, `fabd`, `famax`, `bcax`, `fcadd`, `fcmla`, `fcmeq`, `fcmge`, `mov`, and `fcvtas`.
- Documentation links point to Arm's intrinsic reference for each public function.

## Risks

- Generated-code drift is the main maintenance risk. Fixes in this file must instead be applied to the stdarch generator/spec or they will not survive regeneration.
- Extern LLVM intrinsic bindings are ABI-sensitive. A wrong vector type, return type, `link_name`, or feature gate would compile into incorrect code or fail during codegen.
- Endianness-specific duplicate definitions are easy to regress because little-endian paths are direct but big-endian paths add lane-reversal shuffles. Tests often assert instructions only under little-endian cfgs, so big-endian behavior needs separate scrutiny.
- Many wrappers are safe functions containing unsafe internals. Any unsound assumption about vector layout, `transmute`, lane extraction/insertion, or target features leaks through a stable public API.
- Scalar wrappers that use vector duplicate/extract paths must preserve Arm scalar mask conventions exactly, including all-ones unsigned mask returns.
- Const-generic lane and scale assertions are part of the behavior. Changing assertion ranges would alter compile-time diagnostics and accepted intrinsic calls.
- Some APIs are unstable or architecture-excluded, especially f16, FCMA, and FAMINMAX. Changes need to respect feature gates and tracking issues.
- The visible chunk ends mid-definition for the next intrinsic, so a per-file merge must reconcile this boundary before treating conversion-family coverage as complete.

## Unresolved Cross-Chunk References

- `vcvth_f16_s16` starts at the end of this chunk and continues into the next chunk. Its full body, stability, and any following conversion-family patterns are outside this report's range.
- Many helper functions called here are defined elsewhere in the parent NEON module or in later portions of this generated file, including `vabd_*`, `vget_high_*`, `vdup_n_*`, `vget_lane_*`, `vset_lane_*`, `vdup*_lane*`, and the `vreinterpret*` families.
- This chunk references generator inputs under `crates/stdarch-gen-arm/spec/`, but the generator/spec files are outside the requested source range.
- The complete API ordering and whether all type-width families are exhaustive can only be confirmed by later chunks of `generated.rs`.
