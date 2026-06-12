# Chunk Research: chunk_61420b4026dc_0004

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve/generated.rs`
Line range: 16147-20009

## Scope

This chunk is a generated AArch64 SVE intrinsic slice. It contains 217 complete public unsafe wrappers plus the start of one trailing documentation block whose function body is after the requested range. The visible APIs cover tuple loads (`svld2`, `svld3`, `svld4`), unextended first-faulting loads (`svldff1`), first-faulting gathers, vector-numbered first-faulting loads, and sign/zero-extending first-faulting gather/load variants.

Every complete function is marked `#[inline]`, `#[target_feature(enable = "sve")]`, and `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]`. Most also carry `#[cfg_attr(test, assert_instr(...))]` to bind tests to the expected SVE instruction mnemonic such as `ld2h`, `ld3w`, `ld4d`, `ldff1b`, `ldff1h`, `ldff1w`, or `ldff1d`.

## APIs

Tuple-load wrappers in this range:

- `svld2_s16`, `svld2_s32`, `svld2_s64`, `svld2_u8`, `svld2_u16`, `svld2_u32`, `svld2_u64`.
- `svld2_vnum_{f32,f64,s8,s16,s32,s64,u8,u16,u32,u64}`.
- `svld3_{f32,f64,s8,s16,s32,s64,u8,u16,u32,u64}` and `svld3_vnum_{f32,f64,s8,s16,s32,s64,u8,u16,u32,u64}`.
- `svld4_{f32,f64,s8,s16,s32,s64,u8,u16,u32,u64}` and `svld4_vnum_{f32,f64,s8,s16,s32,s64,u8,u16,u32,u64}`.

Unextended first-faulting load wrappers:

- Contiguous loads `svldff1_{f32,f64,s8,s16,s32,s64,u8,u16,u32,u64}`.
- Gather-by-vector-index and gather-by-vector-offset forms for signed and unsigned 32-bit and 64-bit index/offset vectors, returning matching `f32`, `f64`, `s32`, `s64`, `u32`, or `u64` vectors.
- Gather-by-base-vector forms `svldff1_gather_u32base_*` and `svldff1_gather_u64base_*`, plus scalar `index` and scalar byte `offset` variants.
- Vector-numbered contiguous forms `svldff1_vnum_{f32,f64,s8,s16,s32,s64,u8,u16,u32,u64}`.

Extending first-faulting wrappers:

- Sign-extending contiguous loads `svldff1sb_*`, `svldff1sh_*`, and `svldff1sw_*`, including `vnum` variants.
- Sign-extending gather forms over signed/unsigned 32-bit and 64-bit offset/index vectors and u32/u64 base-vector forms.
- Zero-extending gather forms visible from `svldff1ub_gather_*`, `svldff1uh_gather_*`, and `svldff1uw_gather_*`; this chunk ends before the zero-extend gather family is complete.

Wrappers that directly lower to LLVM declare a local `unsafe extern "unadjusted"` intrinsic with a `#[cfg_attr(target_arch = "aarch64", link_name = "...")]`. Examples include `llvm.aarch64.sve.ld2.sret.*`, `llvm.aarch64.sve.ld3.sret.*`, `llvm.aarch64.sve.ld4.sret.*`, `llvm.aarch64.sve.ldff1.*`, and `llvm.aarch64.sve.ldff1.gather.*`. Other wrappers are typed aliases implemented by casting pointers or vector values and delegating to a signed canonical wrapper.

## Control Flow

The control flow is intentionally shallow and generated:

1. Public wrapper receives a predicate `pg`, pointer/base/offset/index operands, and sometimes `vnum`.
2. For direct LLVM-backed wrappers, the function declares a local extern intrinsic and immediately calls it.
3. Predicate width is adapted with `pg.sve_into()` when the LLVM intrinsic requires `svbool2_t`, `svbool4_t`, or `svbool8_t`; byte-lane forms often pass `svbool_t` directly.
4. Unsigned wrappers commonly call the signed equivalent through `base.as_signed()`, `indices.as_signed()`, `offsets.as_signed()`, or `bases.as_signed()`, then return `.as_unsigned()` or `.as_signed()` as needed.
5. `*_vnum_*` wrappers compute `base.offset(svcntb|svcnth|svcntw|svcntd() as isize * vnum as isize)` and then call the non-`vnum` load.
6. Scalar `index` wrappers for base-vector gathers scale element indexes with `index.unchecked_shl(2)` for 32-bit elements and `index.unchecked_shl(3)` for 64-bit elements, then delegate to byte-offset variants.

There are no loops, branches, allocation paths, locks, or persistent local state in this chunk. Architectural first-fault behavior, active-lane selection, FFR updates, and constrained-unpredictable inactive-lane values are delegated to the SVE instruction selected by LLVM.

## State And Side Effects

All complete APIs are `unsafe` memory-access intrinsics. Their side effects are data loads from addresses selected by `pg`, the base pointer or base-vector operand, and any lane-specific index/offset operands.

First-faulting APIs additionally depend on and update architectural first-fault state. The docs repeatedly state that active lanes are governed by `pg`, the first-fault register (`FFR`), and first-faulting behavior; result lanes corresponding to inactive FFR lanes may have constrained-unpredictable values. This makes these wrappers stateful with respect to SVE FFR even though the Rust function bodies contain no explicit state variables.

Tuple-load APIs return tuple vector types such as `svint16x2_t`, `svfloat32x3_t`, or `svuint64x4_t`. They load interleaved multi-vector data and rely on the caller to provide valid memory for every active element of every tuple component.

Gather-by-base-vector forms accept integer vectors of addresses (`svuint32_t` or `svuint64_t`). Their docs warn that these lane addresses lack Rust pointer provenance and behave similarly to exposed-provenance pointer construction before dereference.

## Dependencies

This chunk depends on the surrounding `core_arch::aarch64::sve` generated type and helper surface:

- SVE vector and predicate types such as `svbool_t`, `svbool2_t`, `svbool4_t`, `svbool8_t`, `svint32_t`, `svuint64_t`, and tuple types like `svint16x2_t`.
- Conversion helpers such as `sve_into()`, `as_signed()`, and `as_unsigned()`.
- SVE vector-length helpers `svcntb`, `svcnth`, `svcntw`, and `svcntd`.
- Rust pointer APIs `offset` and pointer signedness conversion methods.
- LLVM AArch64 SVE intrinsic symbols named by `link_name`.
- The unstable `stdarch_aarch64_sve` feature gate and test-only `assert_instr` machinery.
- Arm intrinsic naming and instruction semantics referenced by the generated rustdoc links.

## Risks And Invariants

- Memory safety is entirely caller-controlled. Pointer `offset` safety, dereference validity, alignment expectations, and per-active-lane address validity must hold for every active lane.
- `vnum` arithmetic scales by runtime vector length. Large positive or negative `vnum` values can make `base.offset(...)` invalid, and the vector length is not known at compile time.
- `index.unchecked_shl(2)` and `index.unchecked_shl(3)` are unchecked scalar shifts used to scale base-vector gather indexes to byte offsets. Callers and generators must preserve the intended element-size relationship.
- First-faulting loads expose FFR-dependent semantics. Consumers must not assume inactive or post-fault lanes are zeroed or preserved unless the architecture guarantees it for a specific operation.
- Address-vector gather APIs are provenance-sensitive. Integer lane addresses can be invalid or non-provenanced even if the numeric value appears plausible.
- Many unsigned wrappers are thin signed-wrapper aliases. A wrong `.as_signed()` or `.as_unsigned()` delegation would compile but could select the wrong intrinsic shape, return type, or lane interpretation.
- Predicate-width conversion is an important invariant. Element widths must use the matching `svbool2_t`, `svbool4_t`, `svbool8_t`, or full `svbool_t` LLVM signature.
- `link_name` strings are ABI-critical. The Rust signatures, return tuple types, and LLVM scalable-vector suffixes such as `nxv16i8`, `nxv8i16`, `nxv4i32`, and `nxv2i64` must remain synchronized.
- `assert_instr` names must match the lowering instruction width. Since this file is generated and highly repetitive, mechanical edits can silently introduce wrong instruction assertions or wrong wrapper delegation.

## Unresolved Cross-Chunk References

- The `svld2` family starts before this chunk with `svld2_s8`; line 16147 begins at the documentation for `svld2_s16`, so complete tuple-load family coverage requires the previous chunk.
- The file-level imports, type aliases, helper traits/methods, feature gates, generation context, and earlier SVE intrinsic families are outside this range.
- The zero-extending first-faulting gather family continues after this chunk. Lines 20004-20009 only show the start of the rustdoc block for `svldff1uw_gather_u64offset_s64`; the attributes, signature, and implementation are in the next chunk.
- Some functions in this chunk delegate to canonical wrappers in earlier or later code. Examples include unsigned tuple loads delegating to signed tuple loads, unsigned first-fault gathers delegating to signed variants, and base/index convenience wrappers delegating to base/offset variants.
- The exact semantics of FFR updates, fault suppression, constrained-unpredictable lanes, and gather addressing require Arm architectural documentation and the LLVM lowering contract, not just this generated Rust wrapper slice.
