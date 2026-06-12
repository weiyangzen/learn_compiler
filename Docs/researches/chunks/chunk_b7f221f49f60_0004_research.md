# Chunk Research: chunk_b7f221f49f60_0004

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve2/generated.rs`
Line range: 15881-20922

## Scope

This chunk is part of the generated Rust `core_arch` AArch64 SVE2 intrinsic wrapper table. The file header outside this range marks the file as generated from `crates/stdarch-gen-arm/spec/`, so this slice should be treated as generated API surface rather than hand-authored algorithm code.

The requested range contains 398 public functions: 333 safe intrinsic wrappers and 65 `pub unsafe fn` non-temporal scatter-store wrappers. It starts inside the `svqsubr_n_s16_z` wrapper whose documentation and attributes begin before line 15881, and it ends inside the `svstnt1*` scatter-by-vector-base family, before the remaining `svstnt1w_scatter_u64base_s64` and unsigned `u64base` wrappers that follow.

## APIs

All visible APIs are AArch64 SVE/SVE2 Rust intrinsic wrappers annotated with:

- `#[inline]`
- `#[target_feature(enable = "sve,sve2")]`
- `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]`
- `#[cfg_attr(test, assert_instr(...))]` instruction checks

Major safe arithmetic, bit, narrowing, and estimate families in this chunk:

- `svqsubr_*`: saturating reversed subtract wrappers. The chunk includes the tail of signed `s16`, signed `s32`/`s64`, and unsigned `u8`/`u16`/`u32`/`u64` variants with `_m`, `_x`, `_z`, and scalar `_n_` forms.
- `svqxtnb_*`, `svqxtnt_*`, `svqxtunb_*`, `svqxtunt_*`: saturating narrow extract bottom/top and signed-to-unsigned narrow conversions for signed and unsigned lane widths.
- `svraddhnb_*`, `svraddhnt_*`, `svrsubhnb_*`, `svrsubhnt_*`: rounding add/subtract narrow high-part bottom/top operations, including scalar `_n_` convenience wrappers.
- `svrax1_s64` and `svrax1_u64`: rotate-left-by-one XOR operations.
- `svrecpe_u32_*` and `svrsqrte_u32_*`: reciprocal and reciprocal-square-root estimate wrappers with `_m`, `_x`, and `_z` predication forms.
- `svrhadd_*`: signed and unsigned rounding halving add for 8/16/32/64-bit lanes, with predicate and scalar forms.
- `svrshl_*`: signed and unsigned rounding shift-left by vector shift counts. Unsigned vector data uses signed shift-count vectors.
- `svrshr_n_*`, `svrshrnb_n_*`, `svrshrnt_n_*`: immediate rounding shift-right and rounding shift-right narrow bottom/top.
- `svrsra_n_*`, `svsra_n_*`: immediate rounding/non-rounding shift-right-and-accumulate.
- `svsbclb_*`, `svsbclt_*`: subtract with carry/borrow long bottom/top, with scalar `_n_` forms for 32/64-bit unsigned lanes.
- `svshllb_n_*`, `svshllt_n_*`: immediate shift-left long bottom/top for signed and unsigned narrow inputs.
- `svshrnb_n_*`, `svshrnt_n_*`: immediate shift-right narrow bottom/top.
- `svsli_n_*` and `svsri_n_*`: shift-left/right insert operations.
- `svsm4e_u32` and `svsm4ekey_u32`: SM4 crypto round/key-schedule primitives.
- `svsqadd_*`: saturating add of signed addend into unsigned accumulator, for `u8`/`u16`/`u32`/`u64` lanes with `_m`, `_x`, `_z`, and `_n_` forms.

The unsafe store APIs cover non-temporal scatter stores:

- Non-truncating `svstnt1_scatter_*` forms for `f32`, `f64`, `s32`, `s64`, `u32`, and `u64`, using pointer base plus signed/unsigned index or offset vectors, vector bases, vector bases plus index, and vector bases plus scalar byte offset.
- Truncating `svstnt1b_scatter_*`, `svstnt1h_scatter_*`, and `svstnt1w_scatter_*` forms that store low 8, 16, or 32 bits from wider `s32`/`u32` or `s64`/`u64` data.
- Zero-offset vector-base convenience wrappers at the end of the chunk delegate to the corresponding `_base_offset_` functions with `offset = 0`.

## Control Flow

The chunk has no loops, branches, trait dispatch, or local mutable control state. Each function is a thin wrapper following one of a few generated patterns:

- Direct LLVM intrinsic call through an `unsafe extern "unadjusted"` declaration with an `llvm.aarch64.sve.*` `link_name`.
- Scalar `_n_` wrapper duplicates the scalar with `svdup_n_*` and calls the vector form.
- `_x` predication wrapper usually aliases `_m`, preserving inactive lanes according to the target intrinsic convention.
- `_z` predication wrapper uses `svsel_*` with a zero vector before calling `_m`, so inactive lanes are zeroed before the operation.
- Unsigned wrappers often reinterpret inputs or outputs through `.as_signed()` and `.as_unsigned()` because the LLVM intrinsic signature is signed-vector typed.
- Narrow/truncating store wrappers cast wide data vectors to smaller `nxv*i*` vector types with `crate::intrinsics::simd::simd_cast` before calling the LLVM store intrinsic.

Immediate forms have const generic immediate parameters such as `IMM2` and `IMM3`. They call `static_assert_range!` before passing the const value to the LLVM intrinsic; examples include `svrshr_n_*`, `svrshrnb_n_*`, `svshllb_n_*`, `svshrnb_n_*`, `svsli_n_*`, `svsra_n_*`, and `svsri_n_*`.

## State And Data Effects

Safe arithmetic and bit-manipulation wrappers are stateless from Rust's perspective. Their effects are the returned scalable vector values produced by target SVE/SVE2 instructions. They do not mutate local or global Rust state.

Predicate values are converted to lane-width-specific predicate types with `pg.sve_into()` where the LLVM intrinsic expects `svbool2_t`, `svbool4_t`, or `svbool8_t`; byte-lane operations can pass `svbool_t` directly. Unsigned vector values are commonly reinterpreted as signed vectors for the intrinsic ABI and then reinterpreted back.

The `svstnt1*` scatter-store wrappers have externally visible memory effects and are `unsafe`. Their docs list the visible safety obligations: per-active-lane `pointer::offset` requirements, dereference/access validity for each active lane, missing provenance for integer vector bases, and non-temporal memory-ordering constraints that may require explicit barriers. These functions return `()` and perform stores only for lanes enabled by `pg`.

## Dependencies

This chunk depends on definitions imported from `super::*`, including SVE vector aliases (`svint8_t`, `svuint64_t`, `svfloat32_t`, `svbool_t`, lane-specific predicate aliases, and `nxv*i*` truncation vector aliases), conversion helpers such as `.sve_into()`, `.as_signed()`, `.as_unsigned()`, and pointer `.as_signed()` methods, plus helper intrinsics like `svdup_n_*` and `svsel_*`.

External compiler dependencies are the linked LLVM AArch64 SVE intrinsics named in local `unsafe extern "unadjusted"` blocks, including `sqsubr`, `uqsubr`, `sqxtn*`, `uqxtn*`, `sqxtun*`, `raddhn*`, `rsubhn*`, `srhadd`/`urhadd`, `srshl`/`urshl`, `srshr`/`urshr`, `srsra`/`ursra`, `ssra`/`usra`, `sli`, `sri`, `sm4e`, `sm4ekey`, `usqadd`, and `stnt1.scatter*`.

Test-only dependencies come from `stdarch_test::assert_instr`, which checks expected instruction mnemonics such as `sqsubr`, `uqsubr`, `raddhnb`, `srshr`, `sm4e`, `usqadd`, `stnt1b`, `stnt1h`, `stnt1w`, and `stnt1d`.

## Risks And Invariants

- Because this is generated public API, manual edits are high risk. The Rust function name, lane type, predicate type, documentation link, `assert_instr` mnemonic, and LLVM `link_name` must stay synchronized.
- The chunk begins on an attribute line for `svqsubr_n_s16_z`; its documentation and earlier signed `s8`/`s16` forms are outside the range. Any complete `svqsubr` family analysis must merge with the prior chunk.
- The chunk ends in the middle of the vector-base truncating non-temporal store family. Later `u64base_s64` and `u64base_u64` zero-offset wrappers are outside this range.
- `_m`, `_x`, and `_z` wrappers encode different inactive-lane semantics. Accidentally routing a `_z` wrapper directly to `_m`, or omitting the `svsel_*` zeroing step, would be a behavioral bug even if the instruction mnemonic still matches.
- Immediate wrappers rely on correct `static_assert_range!` bounds. Off-by-one ranges would either reject valid architecture immediates or allow invalid constants to reach LLVM.
- Unsigned wrappers rely on bit-preserving signed/unsigned reinterprets. These are intended ABI shims, but using value-changing casts instead would corrupt results.
- Unsafe scatter stores have provenance and memory-ordering risks beyond normal vector arithmetic. Integer vector base forms explicitly lack pointer provenance, and non-temporal stores can require explicit barriers in caller code.
- Truncating scatter stores depend on `simd_cast` producing the intended low-width data vector before storage. The API docs promise truncation to 8/16/32 bits, so any change in cast semantics or vector alias type would be critical.

## Unresolved Cross-Chunk References

- Prior chunk: full `svqsubr_s16_z` context and the earlier signed `s8`/`s16` `svqsubr` family members.
- Next chunk: remainder of `svstnt1b/h/w_scatter_u64base_*` zero-offset wrappers and the next intrinsic family after the non-temporal scatter-store block.
- File-level generator/spec context: exact generation rules live under `crates/stdarch-gen-arm/spec/`, outside this source file and outside the requested range.
- Shared SVE type aliases, conversion traits, `static_assert_range!`, `svdup_n_*`, `svsel_*`, and `nxv*i*` aliases are imported from neighboring modules via `super::*` or crate-level intrinsic modules rather than defined here.
