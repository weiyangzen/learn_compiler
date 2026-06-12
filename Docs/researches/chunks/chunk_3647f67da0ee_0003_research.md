# Chunk Research: chunk_3647f67da0ee_0003

Source: `sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/generated.rs`
Line range: 14370-21269

## Scope

This chunk covers the latter part of the generated shared ARM NEON intrinsic table. It starts inside the big-endian implementation of `vext_u16` from the previous chunk, then includes complete families for vector extract, fused multiply-add/subtract, lane/high/low extraction, halving add/subtract, and a large portion of the unsafe `vld1*` load APIs. It ends inside the `vld1q_p8_x4` implementation, immediately before the `vld1_p16_x2` family continues in the next chunk.

## Public API Surface

- `vext*` extract intrinsics:
  - Visible tail of `vext_u16` big-endian implementation from the previous chunk.
  - Complete little/big-endian pairs for `vextq_u32`, `vext_p16`, `vextq_s64`, `vextq_u64`, `vextq_s8`, `vextq_u8`, and `vextq_p8`.
  - These are const-generic APIs using `#[rustc_legacy_const_generics(2)]` and immediate bounds via `static_assert_uimm_bits!`.

- Floating fused multiply-add/subtract:
  - `vfma_f16`, `vfmaq_f16`, `vfma_f32`, `vfmaq_f32`.
  - Scalar-broadcast variants `vfma_n_f32`, `vfmaq_n_f32`.
  - Subtract variants `vfms_f16`, `vfmsq_f16`, `vfms_f32`, `vfmsq_f32`, `vfms_n_f32`, `vfmsq_n_f32`.
  - FP16 forms require `neon,fp16`, are gated away from `arm64ec`, and use the newer FP16 stabilization/unstable attributes visible in this generated file.

- Vector high/low extraction:
  - `vget_high_*` and `vget_low_*` for `f16`, `f32`, `p8`, `p16`, `p64`, signed integer, and unsigned integer vector types.
  - Most definitions are split into `#[cfg(target_endian = "little")]` and `#[cfg(target_endian = "big")]` versions.
  - 64-bit one-lane return forms construct `*_x1_t` wrappers or use `transmute(u64x1::new(...))` for polynomial vectors.

- Lane-to-scalar extraction:
  - `vget_lane_*` and `vgetq_lane_*` for float, polynomial, signed, and unsigned lanes.
  - Uses const-generic lane indexes, usually checked by `static_assert_uimm_bits!`; single-lane 64-bit forms use `static_assert!(IMM5 == 0)`.
  - Big-endian versions reverse vector lane order before `simd_extract!`.

- Halving arithmetic:
  - `vhadd_*`/`vhaddq_*` for signed and unsigned 8/16/32-bit lanes.
  - `vhsub_*`/`vhsubq_*` for signed and unsigned 8/16/32-bit lanes.
  - These wrappers declare target-specific LLVM intrinsics inside each function with `unsafe extern "unadjusted"` and call the local private symbol immediately.

- Unsafe load intrinsics:
  - Duplication loads `vld1_dup_*` and `vld1q_dup_*` for FP, polynomial, signed, and unsigned scalar element types.
  - Plain ARM-only single-register loads `vld1_*` and `vld1q_*` for `f16`, `f32`, integer, and polynomial vectors.
  - Lane loads `vld1_lane_*` and `vld1q_lane_*` insert one loaded scalar into an existing vector.
  - Multi-register load families `_x2`, `_x3`, `_x4` are present for `f16`, `f32`, `p64`, signed, unsigned, and the beginning of `p8`; these mostly use `crate::ptr::read_unaligned(a.cast())`.

## Control Flow and Implementation Patterns

- The generated code is a flat sequence of independent `#[inline]` intrinsic functions. There is no shared runtime dispatch, no loops, and no persistent state.
- Endianness is handled statically with duplicated definitions under `#[cfg(target_endian = "little")]` and `#[cfg(target_endian = "big")]`. Big-endian bodies typically:
  - Reverse the input vector with `simd_shuffle!`.
  - Perform the logical extract/select/insert operation.
  - Reverse the result where a vector is returned.
- `vext*` functions concatenate two vector operands using `simd_shuffle!(a, b, [...])`; the const generic offset is bounded to the log2 lane count.
- FMA functions call `simd_fma(b, c, a)`, matching accumulator semantics `a + b * c`. Scalar `_n_f32` variants first create vector splats via `vdup_n_f32_vfp4` or `vdupq_n_f32_vfp4`.
- FMS functions implement subtract by negating `b` with `simd_neg` and reusing the corresponding FMA wrapper.
- Lane extraction is a direct `simd_extract!` after compile-time lane validation.
- Lane loads are direct `simd_insert!(src, lane, *ptr)`, so the raw pointer dereference is the unsafe operation.
- ARM-only single-register loads call lower-level `vld1_*` LLVM wrappers with alignment constants derived from `crate::mem::align_of::<T>()`.
- Multi-register structure loads use unaligned typed reads of tuple/vector aggregate types. The pointer is cast to the aggregate return type and read with `crate::ptr::read_unaligned`.

## State and Data Dependencies

- No global mutable state is read or written.
- Compile-time state comes from `cfg` attributes:
  - `target_arch` selects ARM vs AArch64/ARM64EC code paths and stability attributes.
  - `target_endian` selects lane-order compensation.
  - target features include `neon`, `v7`, `v8`, `vfp4`, `fp16`, and `aes` depending on the intrinsic.
- Type dependencies include NEON vector aliases such as `int8x16_t`, `uint32x4_t`, `poly64x1_t`, `float16x8_t`, aggregate load types such as `uint64x2x4_t`, and scalar polynomial aliases `p8`, `p16`, `p64`.
- Intrinsic dependencies include `simd_shuffle!`, `simd_extract!`, `simd_insert!`, `simd_fma`, `simd_neg`, `transmute`, splat constructors such as `i16x8::splat`, and target-specific LLVM bindings declared inline for halving arithmetic and some ARM loads.
- Several functions call neighboring public intrinsics in this same generated file, including `vfma_*`, `vfmaq_*`, `vfms_*`, `vld1_lane_f16`, `vld1q_lane_f16`, and arch-specific `crate::core_arch::{arm,aarch64}::vld1_*` wrappers.

## Safety and Risk Notes

- All `vld1*` APIs in this chunk are `unsafe` because callers must supply valid pointers to enough initialized memory for the requested element or aggregate load.
- Duplication loads dereference `*ptr`; misaligned pointers can still be UB at the Rust dereference level unless the implementation routes through an unaligned read. The multi-register `_xN` forms explicitly use `read_unaligned`, but many scalar duplication/lane forms do not.
- `_x2`, `_x3`, and `_x4` structure loads depend on the memory layout of aggregate NEON tuple types matching the architecture intrinsic ABI. This is generated code, but it is a key cross-type contract.
- Big-endian shuffle masks are easy to regress because the logical lane index must remain stable while physical vector order is reversed. The visible pattern is consistent in this chunk.
- Const generic lane and offset bounds are compile-time guarded. For one-lane 64-bit forms, `static_assert!(LANE == 0)`/`static_assert!(IMM5 == 0)` prevents invalid insertion/extraction.
- FP16 functions have extra cfg exclusions for `arm64ec` and unstable feature gates. Any refactor must preserve these gates to avoid exposing unsupported ABI or instruction combinations.
- Halving arithmetic depends on exact LLVM intrinsic names differing by architecture, signedness, lane width, and vector width. Link-name mistakes would usually compile-fail or produce wrong instruction selection.

## Unresolved Cross-Chunk References

- The chunk begins after the signature and most attributes for the big-endian `vext_u16` implementation. The source of that function is in the previous chunk; only its final shuffle and closing braces are visible here.
- The chunk ends before `vld1_p16_x2` and subsequent polynomial 16-bit multi-load functions, which continue in the next chunk.
- Type aliases, SIMD macro definitions, `static_assert*` macros, `transmute`, splat vector constructors, and low-level LLVM intrinsic declarations are defined elsewhere in `core_arch` or earlier in the file.
- ARM/AArch64 arch-specific wrappers referenced by `crate::core_arch::arm::vld1_*` and `crate::core_arch::aarch64::vld1_*` are outside this chunk.
