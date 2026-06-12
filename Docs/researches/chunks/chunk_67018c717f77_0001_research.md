# Chunk Research: chunk_67018c717f77_0001

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve2/generated.rs`
Line range: 1-5440

## Scope

This chunk is the opening segment of an automatically generated AArch64 SVE2 intrinsic wrapper file. It begins with the generation warning and regeneration command, enables `#![allow(improper_ctypes)]`, conditionally imports `stdarch_test::assert_instr` for tests, and imports sibling definitions with `use super::*`.

All public APIs in this range are `#[inline]`, `#[target_feature(enable = "sve,sve2")]`, and unstable under `stdarch_aarch64_sve` issue `145052`. The APIs expose Rust functions named after Arm SVE/SVE2 ACLE intrinsics and generally lower to `llvm.aarch64.sve.*` intrinsics through local `unsafe extern "unadjusted"` declarations.

## API Families Covered

- Lines 15-716: absolute-difference families: `svaba_*`, `svabalb_*`, `svabalt_*`, `svabdlb_*`, and `svabdlt_*` for signed and unsigned integer vectors, plus scalar `_n_` forms.
- Lines 719-902: pairwise add-and-accumulate long `svadalp_*_{m,x,z}` for signed and unsigned widening accumulation.
- Lines 905-990: unsigned add-with-carry long bottom/top `svadclb_*` and `svadclt_*`.
- Lines 993-1569: narrowing, long, bottom/top, bottom+top, and wide add helpers: `svaddhnb_*`, `svaddhnt_*`, `svaddlb_*`, `svaddlbt_*`, `svaddlt_*`, `svaddwb_*`, and `svaddwt_*`.
- Lines 1572-1773: pairwise add `svaddp_*_{m,x}` for floating-point, signed integer, and unsigned integer vector element widths.
- Lines 2040-2085: AES round and mix-column wrappers: `svaesd_u8`, `svaese_u8`, `svaesimc_u8`, and `svaesmc_u8`.
- Lines 2092-2993: bit-manipulation wrappers: `svbcax_*`, `svbdep_*`, `svbext_*`, `svbgrp_*`, `svbsl1n_*`, `svbsl2n_*`, and `svbsl_*`.
- Lines 2996-3469: complex arithmetic wrappers with const immediates: `svcadd_*`, `svcdot*`, and `svcmla*`.
- Lines 3473-3568: floating conversion wrappers: `svcvtlt_f64_f32_*`, `svcvtnt_f32_f64_*`, `svcvtx_f32_f64_*`, and `svcvtxnt_f32_f64_*`.
- Lines 3571-4048: bitwise XOR and interleaving XOR wrappers: `sveor3_*`, `sveorbt_*`, and `sveortb_*`.
- Lines 4051-4512: halving add `svhadd_*_{m,x,z}` and `_n_` scalar forms.
- Lines 4515-4587: histogram count/segment wrappers: `svhistcnt_*_z` and `svhistseg_*`.
- Lines 4590-5440: halving subtract and reversed halving subtract families: `svhsub_*_{m,x,z}` and the start of `svhsubr_*_{m,x,z}`. The chunk ends at the call expression inside `svhsubr_n_u32_x`.

## Control Flow

The control flow is intentionally shallow and generated. Direct vector forms declare a private LLVM intrinsic symbol inside the function and immediately call it in a small `unsafe` block. Scalar `_n_` variants duplicate the scalar operand with a type-matched `svdup_n_*` helper and call the vector form.

Predicate forms use a small wrapper hierarchy. `_m` forms are the intrinsic-backed implementation. `_x` forms generally delegate directly to `_m` with the same inputs. `_z` forms zero inactive lanes by selecting `op1` under `pg` and a zero vector otherwise, then call `_m`. Examples in this chunk use `svsel_*` with `svdup_n_*(0)` for integer types and `svdup_n_f32(0.0)` for a floating zeroing conversion case.

Unsigned variants often reuse signed LLVM intrinsic signatures because the underlying vector bit representation is identical. They convert inputs with `.as_signed()`, call a signed or signed-typed intrinsic wrapper, then return `.as_unsigned()`. This pattern is visible in many unsigned arithmetic, bit-manipulation, histogram, and halving operations.

Const-immediate complex arithmetic functions add compile-time guards before dispatch:

- `svcadd_*` accepts rotations `90` or `270`.
- `svcdot*` and `svcmla*` accept rotations `0`, `90`, `180`, or `270`.
- Lane forms validate `IMM_INDEX` ranges, commonly `0..=3` for 16-bit lanes and `0..=1` for 32-bit/64-bit accumulation shapes.

## State And Data

No mutable module state is introduced. Each function is pure from Rust's perspective except for target-feature requirements and reliance on LLVM codegen semantics. There are no structs, enums, static data, or caches in this range.

The important state is encoded in vector arguments, predicate masks, const immediates, and inactive/even lane passthrough values. Several top/narrowing functions preserve one half of an output vector through parameters named `even`, while bottom/top widening functions rely on the Arm instruction lane-selection semantics rather than explicit Rust-side lane indexing.

## Dependencies

This chunk depends on definitions imported by `use super::*`, including SVE vector and predicate types such as `svint8_t`, `svuint32_t`, `svfloat64_t`, `svbool_t`, element-width predicate aliases like `svbool2_t`, `svbool4_t`, and `svbool8_t`, and helper methods such as `.sve_into()`, `.as_signed()`, and `.as_unsigned()`.

It also depends on sibling intrinsic wrappers from outside this chunk or elsewhere in the module namespace:

- Scalar duplication helpers such as `svdup_n_s8`, `svdup_n_u32`, and `svdup_n_f32`.
- Predicate select helpers such as `svsel_s16`, `svsel_u64`, and related type-specific forms.
- `transmute_unchecked`, referenced directly or through `crate::intrinsics::transmute_unchecked` in floating conversion `_x` wrappers.
- Compile-time assertion macros `static_assert!` and `static_assert_range!`.
- Test-only `assert_instr` support from `stdarch_test`.

The generated wrappers bind to LLVM AArch64 SVE/SVE2 intrinsic names via `#[cfg_attr(target_arch = "aarch64", link_name = "...")]`. The ABI is declared as `unsafe extern "unadjusted"`, which makes the exact vector ABI and LLVM symbol contract part of the correctness boundary.

## Risks

- The file is generated and explicitly says not to modify it directly. Manual edits risk being overwritten and should instead be made in `crates/stdarch-gen-arm/spec/` followed by regeneration.
- LLVM intrinsic symbol names, vector element widths, and Rust wrapper types must remain exactly aligned. Many unsigned wrappers intentionally call signed-typed externs; this is safe only because the signed/unsigned view is a bitcast over the same vector layout.
- Predicate conversion is width-sensitive. Functions operating on 16/32/64-bit elements often call externs expecting `svbool8_t`, `svbool4_t`, or `svbool2_t`; using `pg.sve_into()` with the wrong width would miscompile or fail codegen.
- `_z` forms implement zeroing in wrapper code through `svsel_*` rather than through distinct LLVM intrinsics. Their correctness depends on matching ACLE inactive-lane semantics and on using the right zero vector type.
- Const-immediate wrappers rely on `static_assert!` and `static_assert_range!` to reject invalid rotations and lane indexes. If those macros are unavailable or altered, invalid immediate values could reach LLVM intrinsic calls.
- Floating conversion `_x` wrappers use `transmute_unchecked` to synthesize inactive values from a differently shaped vector. This is a compact generated pattern but is sensitive to scalable vector layout assumptions.
- The chunk boundary is not a semantic boundary. Line 5440 is inside the body of `svhsubr_n_u32_x`; the closing brace and following `svhsubr_u32_z` wrappers are outside this requested range.

## Unresolved Cross-Chunk References

- The completion of the `svhsubr` unsigned 32-bit and wider family begins immediately after line 5440, including `svhsubr_u32_z`, `svhsubr_n_u32_z`, and likely remaining unsigned `u64` forms.
- Types, casts, predicate conversion traits, duplication helpers, selection helpers, assertion macros, and `transmute_unchecked` are defined outside this generated chunk and must be resolved in surrounding modules.
- Later chunks likely continue additional SVE2 generated intrinsic families and may share the same wrapper conventions; this report should be merged with adjacent chunk reports before making file-level conclusions.
- The generation source under `crates/stdarch-gen-arm/spec/` is the authoritative source for API shape and should be consulted for any attempted fixes, but it is outside this source-line chunk.
