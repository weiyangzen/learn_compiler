# Chunk Research: chunk_b0d912755d8b_0002

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve2/generated.rs`
Line range: 5441-10211

## Scope

This chunk is a generated Rust binding section for AArch64 SVE/SVE2 intrinsics. It begins in the middle of the `svhsubr_u32` halving-subtract-reversed family, then defines the complete `u64` tail of that family, a large block of unsafe non-temporal gather-load wrappers, pairwise floating/integer min/max and match wrappers, multiply-add/subtract lane and long variants, move-long aliases, and starts the `svmul_lane_*` multiply-lane family before the chunk ends.

All exported functions are annotated with `#[inline]`, `#[target_feature(enable = "sve,sve2")]`, `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]`, and `#[cfg_attr(test, assert_instr(...))]` with the expected instruction mnemonic.

## APIs Covered

- Halving subtract reversed:
  - `svhsubr_u32_z`, `svhsubr_n_u32_z`
  - `svhsubr_u64_m`, `svhsubr_n_u64_m`, `svhsubr_u64_x`, `svhsubr_n_u64_x`, `svhsubr_u64_z`, `svhsubr_n_u64_z`
- Non-temporal unextended gather loads:
  - `svldnt1_gather_{s64,u64}index_{f64,s64,u64}`
  - `svldnt1_gather_{s64,u32,u64}offset_{f32,f64,s32,s64,u32,u64}`
  - `svldnt1_gather_{u32,u64}base_{f32,s32,u32,f64,s64,u64}`
  - `svldnt1_gather_{u32,u64}base_index_*`
  - `svldnt1_gather_{u32,u64}base_offset_*`
- Non-temporal sign-extending gather loads:
  - `svldnt1sb_*`, `svldnt1sh_*`, and `svldnt1sw_*` families for offset, base, and index forms, returning signed or unsigned widened vectors.
- Non-temporal zero-extending gather loads:
  - `svldnt1ub_*`, `svldnt1uh_*`, and `svldnt1uw_*` families for offset, base, and index forms, returning signed or unsigned widened vectors.
- Floating exponent classification:
  - `svlogb_f32_m`, `svlogb_f32_x`, `svlogb_f32_z`
  - `svlogb_f64_m`, `svlogb_f64_x`, `svlogb_f64_z`
- Predicate match:
  - `svmatch_s8`, `svmatch_s16`, `svmatch_u8`, `svmatch_u16`
- Pairwise max/min operations:
  - `svmaxnmp_f32/f64_{m,x}`
  - `svmaxp_f32/f64_{m,x}`, `svmaxp_s8/s16/s32/s64_{m,x}`, `svmaxp_u8/u16/u32/u64_{m,x}`
  - `svminnmp_f32/f64_{m,x}`
  - `svminp_f32/f64_{m,x}`, `svminp_s8/s16/s32/s64_{m,x}`, `svminp_u8/u16/u32/u64_{m,x}`
- Lane multiply-add/subtract operations:
  - `svmla_lane_s16/s32/s64/u16/u32/u64`
  - `svmls_lane_s16/s32/s64/u16/u32/u64`
- Long multiply-add/subtract operations:
  - Bottom variants: `svmlalb_lane_*`, `svmlalb_*`, `svmlalb_n_*`, `svmlslb_lane_*`, `svmlslb_*`, `svmlslb_n_*`
  - Top variants: `svmlalt_lane_*`, `svmlalt_*`, `svmlalt_n_*`, `svmlslt_lane_*`, `svmlslt_*`, `svmlslt_n_*`
- Move-long aliases:
  - `svmovlb_s16/s32/s64/u16/u32/u64`
  - `svmovlt_s16/s32/s64/u16/u32/u64`
- Multiply-lane family start:
  - `svmul_lane_f32`, `svmul_lane_f64`, and the start of `svmul_lane_s16`

## Control Flow

The control flow is deliberately flat and generated:

- Direct intrinsic shims declare a local `unsafe extern "unadjusted"` function with a target-specific `link_name` such as `llvm.aarch64.sve.ldnt1.gather.index.nxv2f64`, then immediately call it inside an `unsafe` block.
- Type alias wrappers forward to a canonical signed implementation, using `.as_signed()` or `.as_unsigned()` to reinterpret SVE vector wrappers without changing lane bits.
- Scalar immediate wrappers use `svdup_n_*` to splat a scalar argument into a vector before delegating to the vector form.
- `_x` predication forms generally delegate to the `_m` form with the original operands, while `_z` forms supply zeroed inactive lanes with `svdup_n_*` or `svsel_*`.
- Gather base forms without explicit offset delegate to their `_base_offset_*` counterpart with offset `0`.
- Gather base index forms convert element index to byte offset with `index.unchecked_shl(1)`, `unchecked_shl(2)`, or `unchecked_shl(3)` depending on element size.
- Sign- and zero-extending loads call narrower LLVM load intrinsics returning `nxv*i8`, `nxv*i16`, or `nxv*i32`, then widen through `crate::intrinsics::simd::simd_cast`.
- Pairwise `_x` max/min wrappers are simple aliases to `_m`; there are no `_z` forms in this visible range.
- Lane functions use const generic `IMM_INDEX`, enforce legal lane ranges with `static_assert_range!`, and pass the immediate through to the LLVM intrinsic.
- `svmovlb_*` and `svmovlt_*` are aliases implemented through `svshllb_n_*::<0>` and `svshllt_n_*::<0>` respectively, so their real lowering depends on shift-long functions elsewhere in the file.

## State and Side Effects

This chunk defines no mutable Rust state, static data, global initialization, loops, or branches. Most functions are pure vector operations from Rust's perspective except the unsafe non-temporal gather-load wrappers, which read memory at addresses derived from active predicate lanes. The gather APIs are the only visible operations with external side effects: they dereference lane-specific addresses and rely on the caller to uphold pointer/provenance/alignment/addressability and non-temporal memory-ordering requirements.

The const-generic lane APIs add compile-time state through `IMM_INDEX`, but no runtime state. Predicate values control active/inactive lanes, not control-flow branching in Rust code.

## Dependencies

Visible dependencies include:

- SVE vector and predicate wrapper types such as `svbool_t`, `svbool2_t`, `svbool4_t`, `svbool8_t`, `svint*_t`, `svuint*_t`, and `svfloat*_t`.
- Narrow scalable vector carrier types such as `nxv2i8`, `nxv2i16`, `nxv2i32`, `nxv4i8`, `nxv4i16`, `nxv2u8`, `nxv2u16`, and `nxv2u32`.
- Conversion helpers and methods: `.sve_into()`, `.as_signed()`, `.as_unsigned()`, `base.as_signed()`, and `transmute_unchecked`.
- Vector splat/select helpers: `svdup_n_*` and `svsel_*`.
- Shift-long helpers referenced by move-long aliases: `svshllb_n_*` and `svshllt_n_*`.
- Compile-time validation macro `static_assert_range!`.
- `crate::intrinsics::simd::simd_cast` for sign/zero extension after narrow LLVM loads.
- LLVM AArch64 SVE intrinsics named through `#[cfg_attr(target_arch = "aarch64", link_name = "...")]`.
- Test-time instruction assertions from `#[cfg_attr(test, assert_instr(...))]`.

## Risks and Correctness Notes

- The gather-load functions are unsafe for good reason: each active lane can dereference a distinct address. Incorrect base pointers, indices, offsets, exposed-provenance base values, or inactive-lane assumptions can cause undefined behavior or memory-ordering bugs.
- Non-temporal load documentation is repeated across the chunk and notes that explicit barriers may be required. These wrappers do not enforce barriers.
- Base-address gather forms accept integer vector addresses and explicitly lack provenance. This is a high-risk API surface compared with pointer-plus-index forms.
- `index.unchecked_shl(...)` assumes the generator supplies a shift count that is always valid. It is valid for fixed constants 1, 2, and 3 here, but it also means overflow/wrap behavior follows the intrinsic contract rather than checked Rust indexing semantics.
- Many unsigned wrappers call signed LLVM intrinsic declarations and reinterpret lanes back to unsigned. That is expected for bit-identical vector operations, but any generator mismatch in signedness, lane width, or predicate granularity would silently affect ABI/lowering.
- Predicate width conversions are easy to get wrong in generated code. This chunk uses raw `svbool_t` for 8-bit lanes, `svbool8_t` for 16-bit lanes, `svbool4_t` for 32-bit lanes, and `svbool2_t` for 64-bit lanes.
- `svlogb_*_x` uses `transmute_unchecked(op)` as inactive data for integer output lanes. This depends on SVE float/int vector representations matching for inactive lane pass-through semantics.
- Lane immediate ranges vary by element width (`0..=7`, `0..=3`, `0..=1`). The const assertions are the main guard against invalid LLVM immediate operands.
- The chunk boundary cuts through generated families. Reviewers should avoid treating this report as complete coverage for all `svhsubr_*` or `svmul_lane_*` variants.

## Unresolved Cross-Chunk References

- Lines before 5441 contain the start of the `svhsubr_u32` family, including at least `svhsubr_u32_m`, `svhsubr_n_u32_m`, `svhsubr_u32_x`, and `svhsubr_n_u32_x`; this chunk only sees their use by the `_z` forms.
- The file-level definitions/imports for SVE vector wrapper types, `nxv*` vector aliases, conversion traits, `static_assert_range!`, and `transmute_unchecked` are outside this chunk.
- The `svshllb_n_*` and `svshllt_n_*` shift-long functions used by `svmovlb_*` and `svmovlt_*` are not visible in this range.
- The `svmul_lane_s16` function begins near the chunk end and later `svmul_lane_s32/s64/u*` variants continue after line 10211.
- Any generator templates or scripts that produce this repetitive structure are not in this chunk, so this report cannot verify whether omissions in the visible variant matrix are intentional or generated elsewhere.
