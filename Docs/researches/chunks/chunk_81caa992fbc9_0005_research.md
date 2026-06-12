# Chunk Research: chunk_81caa992fbc9_0005

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve2/generated.rs`
Line range: 20923-23881

## Scope

This chunk covers a generated section of Rust `core_arch` AArch64 SVE2 intrinsics. It begins with the closing brace of a preceding function, then defines public wrappers for non-temporal scatter stores, subtract/narrow/long/wide arithmetic, table lookup, unpack/extend, saturating add, predicate-generating while comparisons, read/write conflict predicates, and bitwise XOR-and-rotate.

All exported functions are `#[inline]`, require `#[target_feature(enable = "sve,sve2")]`, and are gated by `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]`. Most direct wrappers declare an `unsafe extern "unadjusted"` LLVM intrinsic with `#[cfg_attr(target_arch = "aarch64", link_name = "...")]`, then call it from a small Rust wrapper. Test-only `#[cfg_attr(test, assert_instr(...))]` annotations encode expected instruction mnemonics.

## APIs Defined In This Chunk

### Non-Temporal Scatter Stores

Lines 20935-21270 expose `svstnt1*` scatter wrappers for truncating non-temporal stores:

- `svstnt1w_scatter_u64base_s64`, `svstnt1b_scatter_u64base_u64`, `svstnt1h_scatter_u64base_u64`, and `svstnt1w_scatter_u64base_u64` are zero-offset convenience wrappers that call corresponding `_offset_` APIs defined outside this chunk.
- `svstnt1h_scatter_s64index_s64` and `svstnt1w_scatter_s64index_s64` are direct intrinsic bindings to `llvm.aarch64.sve.stnt1.scatter.index.nxv2i16` and `llvm.aarch64.sve.stnt1.scatter.index.nxv2i32`. They cast 64-bit data down to halfword/word vector element types with `crate::intrinsics::simd::simd_cast`, convert predicates with `pg.sve_into()`, and dereference lane-selected addresses.
- Unsigned and unsigned-index variants reuse the signed-index direct wrappers through `as_signed()` on bases, indices, and data.
- `_u32base_index_*` and `_u64base_index_*` wrappers convert element indexes to byte offsets using `index.unchecked_shl(1)` for halfword stores and `index.unchecked_shl(2)` for word stores, then call `_offset_` APIs defined earlier.

These functions are `pub unsafe fn` because they perform memory stores. Their docs require valid per-active-lane address calculations, dereferenceable target memory, provenance awareness for vector base-address forms, and non-temporal memory-ordering care.

### Subtract Narrow, Long, And Wide

Lines 21278-22187 define subtract families across signed and unsigned integer vector widths:

- `svsubhnb_*` and `svsubhnt_*` subtract same-width inputs and narrow the high part into bottom or top halves. Signed base forms bind to `llvm.aarch64.sve.subhnb.*` and `llvm.aarch64.sve.subhnt.*`; unsigned forms generally reinterpret through signed wrappers and return `as_unsigned()`.
- `svsublb_*`, `svsublt_*`, `svsublbt_*`, and `svsubltb_*` subtract narrower inputs and widen results. Signed direct forms bind to `ssubl*` LLVM intrinsics; unsigned bottom/top forms bind to `usubl*` intrinsics while using signed ABI vector types internally. `svsublbt_*` and `svsubltb_*` are signed-only in this visible range.
- `svsubwb_*` and `svsubwt_*` subtract a narrow bottom/top half from a wide accumulator. Signed forms bind to `ssubw*`; unsigned forms bind to `usubw*` and reinterpret signed ABI arguments/results.
- Every `_n_` scalar variant duplicates the scalar into an SVE vector with `svdup_n_*`, then delegates to the vector form.

These are safe Rust functions. Their internal `unsafe` is limited to calling compiler intrinsics and using vector reinterpretation helpers.

### Table Lookup And Extend

Lines 22196-22668 define table and unpack/extend wrappers:

- `svtbl2_f32`, `svtbl2_f64`, `svtbl2_s8`, `svtbl2_s16`, `svtbl2_s32`, and `svtbl2_s64` split a two-vector table with `svget2_*::<0>` and `svget2_*::<1>`, cast unsigned indices to signed, and bind to `llvm.aarch64.sve.tbl2.*`.
- `svtbl2_u8`, `svtbl2_u16`, `svtbl2_u32`, and `svtbl2_u64` delegate to signed table lookups using `data.as_signed()` and convert results back to unsigned.
- `svtbx_*` wraps single-vector table lookup with fallback/merging. Float and signed integer forms bind to `llvm.aarch64.sve.tbx.*`; unsigned forms delegate through signed wrappers.
- `svunpkhi_b` and `svunpklo_b` unpack predicate halves via `llvm.aarch64.sve.punpkhi.nxv16i1` and `punpklo`, converting narrow predicate return types back to `svbool_t` with `sve_into()`.
- `svunpkhi_s*`/`svunpklo_s*` sign-extend high/low halves via `sunpk*`; `svunpkhi_u*`/`svunpklo_u*` zero-extend via `uunpk*` and reinterpret signed ABI return types as unsigned.

### Saturating Add With Unsigned Addend

Lines 22684-22907 define `svuqadd_s{8,16,32,64}_{m,x,z}` and scalar `_n_` variants. The direct `_m` forms bind to `llvm.aarch64.sve.suqadd.*`, taking a signed accumulator and unsigned addend. For 16/32/64-bit lanes, predicates are narrowed with `pg.sve_into()` to `svbool8_t`, `svbool4_t`, or `svbool2_t`.

The `_x` forms are aliases to `_m` in this generated layer. The `_z` forms zero inactive lanes in `op1` first with `svsel_s*` and `svdup_n_s*(0)`, then call `_m`. Scalar `_n_` forms use `svdup_n_u*`.

### While Predicates

Lines 22916-23420 define scalar compare predicate generators:

- `svwhilege_b{8,16,32,64}_s32` and `_s64` bind to signed `llvm.aarch64.sve.whilege.*` intrinsics.
- `svwhilege_b{8,16,32,64}_u32` and `_u64` bind to unsigned/higher-or-same `llvm.aarch64.sve.whilehs.*` intrinsics, passing operands through `as_signed()` because the LLVM signatures use signed integer types.
- `svwhilegt_b{8,16,32,64}_s32` and `_s64` bind to signed `llvm.aarch64.sve.whilegt.*`.
- `svwhilegt_b{8,16,32,64}_u32` and `_u64` bind to unsigned/higher-than `llvm.aarch64.sve.whilehi.*`.

The `b8` variants return full `svbool_t` directly. Wider predicate granularities return `svbool8_t`, `svbool4_t`, or `svbool2_t` from LLVM and convert to `svbool_t` with `sve_into()`.

### Read/Write Conflict Predicates

Lines 23425-23783 define generic private helpers plus public typed wrappers:

- `svwhilerw_8ptr`, `_16ptr`, `_32ptr`, and `_64ptr` cast typed pointers to `*const crate::ffi::c_void`, call `llvm.aarch64.sve.whilerw.{b,h,s,d}.nxv*i1.p0`, and normalize predicate widths with `sve_into()` where needed.
- `svwhilerw_f32`, `svwhilerw_f64`, `svwhilerw_s8`, `svwhilerw_s16`, `svwhilerw_s32`, `svwhilerw_s64`, `svwhilerw_u8`, `svwhilerw_u16`, `svwhilerw_u32`, and `svwhilerw_u64` dispatch to the helper matching element width.
- `svwhilewr_8ptr`, `_16ptr`, `_32ptr`, and `_64ptr` mirror that pattern for `llvm.aarch64.sve.whilewr.*`.
- `svwhilewr_f32`, `svwhilewr_f64`, signed integer wrappers, and unsigned integer wrappers dispatch by element width.

These public functions are `pub unsafe fn` because their docs require `pointer::byte_offset_from` safety constraints for at least `op1` and `op2`.

### XOR And Rotate

Lines 23792-23880 define `svxar_n_s{8,16,32,64}` and `svxar_n_u{8,16,32,64}`. The signed forms bind to `llvm.aarch64.sve.xar.nxv*i*`, accept a const immediate `IMM3`, and enforce lane-width-specific ranges with `static_assert_range!`: `1..=8`, `1..=16`, `1..=32`, or `1..=64`. Unsigned forms repeat the range assertion and delegate through signed forms with `as_signed()`/`as_unsigned()`.

## Control Flow

The control flow is intentionally shallow and generated:

- Direct intrinsic wrappers declare a local extern function, then immediately call it.
- Scalar `_n_` variants duplicate the scalar into a vector and tail-call the vector variant.
- Unsigned variants frequently reinterpret operands/results and tail-call signed variants or signed-ABI LLVM declarations.
- Predicate-width-sensitive functions convert between `svbool_t` and width-specific predicate vector types with `sve_into()`.
- Zeroing predicate forms, such as `svuqadd_*_z`, build a zeroed inactive-lane operand with `svsel_*` before delegating.
- Scatter index forms either directly call LLVM scatter intrinsics or translate indexes to byte offsets before calling out-of-chunk offset forms.

There are no loops, persistent branches, heap allocations, or local mutable state in this chunk. The only visible generic dispatch is the pointer helper pattern for `whilerw`/`whilewr`, where public typed wrappers choose a private helper based on element width.

## State And Data Effects

Most APIs are pure vector computations from the Rust type-system perspective. They produce new SVE vectors or predicates and do not mutate Rust-visible local state.

The scatter-store APIs are the major side-effecting operations. They write truncated lane data to calculated memory addresses for active predicate lanes, and their behavior depends on pointer validity, lane activity, base/index arithmetic, and non-temporal memory rules.

The `svwhilerw_*` and `svwhilewr_*` APIs do not dereference in Rust code, but they compute conflict predicates from pointer relationships and rely on pointer distance semantics. The public API is unsafe because callers must uphold pointer offset constraints documented on each wrapper.

Const-immediate `svxar_n_*` wrappers have compile-time state constraints through `static_assert_range!`; invalid immediates are rejected at compile time rather than handled dynamically.

## Dependencies

This chunk depends on vector, predicate, and tuple types defined elsewhere in `core_arch`, including `svbool_t`, `svbool2_t`, `svbool4_t`, `svbool8_t`, signed/unsigned integer vector types, float vector types, and tuple vector types such as `svfloat32x2_t` and `svint8x2_t`.

It also depends on helper APIs and traits/macros outside this range:

- Reinterpretation helpers: `as_signed()`, `as_unsigned()`, pointer `as_signed()`, and `sve_into()`.
- Duplication/select/extraction helpers: `svdup_n_*`, `svsel_*`, and `svget2_*`.
- Compile-time immediate validation: `static_assert_range!`.
- Lower-level SIMD casting: `crate::intrinsics::simd::simd_cast`.
- FFI type `crate::ffi::c_void`.
- Earlier generated store-offset APIs such as `svstnt1w_scatter_u64base_offset_s64`, `svstnt1b_scatter_u64base_offset_u64`, `svstnt1h_scatter_u32base_offset_*`, and related variants.
- LLVM AArch64 SVE/SVE2 intrinsic names referenced by `link_name`, including `stnt1.scatter.index`, `subhnb`, `subhnt`, `ssubl*`, `usubl*`, `ssubw*`, `usubw*`, `tbl2`, `tbx`, `punpk*`, `sunpk*`, `uunpk*`, `suqadd`, `whilege`, `whilehs`, `whilegt`, `whilehi`, `whilerw`, `whilewr`, and `xar`.

The surrounding crate supplies the stability attributes, target-feature behavior, and test-only `assert_instr` macro.

## Risks And Invariants

- The chunk starts with a lone closing brace at line 20923. The function it closes is outside this chunk and must be resolved by neighboring research if exact prior API boundaries matter.
- The store wrappers are unsafe for normal memory reasons plus SVE-specific lane predication. Inactive lanes must not be assumed to validate otherwise invalid addresses, and active-lane calculations must satisfy `pointer::offset` constraints.
- Base-vector scatter forms document missing provenance for `bases`. That makes these APIs sensitive to Rust pointer provenance rules and to codegen changes around exposed provenance.
- Non-temporal stores may require explicit barriers. The wrapper layer does not enforce ordering.
- `index.unchecked_shl(1)` and `index.unchecked_shl(2)` assume valid shift amounts and use wrapping bit-level scaling semantics from the intrinsic design. Callers/generators must preserve the intended element-to-byte scale.
- Many unsigned wrappers rely on signed ABI declarations and bit reinterpretation. Correctness depends on `as_signed()`/`as_unsigned()` preserving lane bits and LLVM intrinsic semantics being independent of Rust signedness except where distinct signed/unsigned LLVM intrinsics are selected.
- Predicate conversion must match element width. A wrong `svbool*_t` type would miscompile lane activity; this chunk consistently maps 8/16/32/64-bit element predicates to full/8/4/2 predicate vector types.
- `_x` forms of `svuqadd` delegate to `_m`, so they do not implement a distinct inactive-lane policy in this generated wrapper layer. Consumers must rely on the documented ACLE meaning and emitted instruction behavior.
- `svxar_n_*` immediate bounds are strict and lane-width-dependent. Any generator change must keep `assert_instr(xar, IMM3 = 1)` tests and `static_assert_range!` in sync.
- Local extern blocks use `unsafe extern "unadjusted"`, making ABI shape tightly coupled to Rust compiler and LLVM intrinsic expectations.

## Unresolved Cross-Chunk References

- The preceding function ending at line 20923 is outside this chunk.
- The offset-based `svstnt1*_scatter_*_offset_*` functions called by convenience/index wrappers are defined before this range.
- Type definitions for all SVE vectors, predicates, and tuple vectors are outside this generated file slice or earlier in the module.
- Helper implementations for `as_signed`, `as_unsigned`, `sve_into`, `svdup_n_*`, `svsel_*`, `svget2_*`, `simd_cast`, and `static_assert_range!` are outside this chunk.
- The generated pattern likely continues after line 23881 with additional `svxar` or later alphabetic intrinsics, so this report does not describe the end of the source file.
