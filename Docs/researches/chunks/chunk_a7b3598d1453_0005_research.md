# Chunk Research: chunk_a7b3598d1453_0005

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve/generated.rs`
Line range: 20010-23921

## Scope

This chunk is a generated Rust `core_arch` SVE intrinsic wrapper slice. It begins in the middle of the first-faulting load family and ends just after the `_x` scalar-immediate signed 8-bit multiply-add wrapper, with the next `svmad_s8_z` documentation starting at the boundary.

The visible APIs cover:

- first-faulting SVE loads and gathers (`svldff1*`),
- non-faulting loads (`svldnf1*`),
- non-temporal loads (`svldnt1*`),
- vector length queries (`svlen_*`),
- logical shift left wrappers (`svlsl*`),
- logical shift right wrappers (`svlsr*`),
- the start of multiply-add wrappers (`svmad_f32*`, `svmad_f64*`, `svmad_s8_m`, `svmad_n_s8_m`, `svmad_s8_x`, `svmad_n_s8_x`).

Every visible function is marked `#[target_feature(enable = "sve")]` and `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]`. Many direct wrappers also have `#[cfg_attr(test, assert_instr(...))]` to check the expected AArch64 instruction mnemonic.

## APIs And Behavior

- `svldff1*_gather_*` wrappers expose first-faulting gathers using vector offsets, vector bases, scalar offsets, or scalar indices. The signed-return variants generally delegate to unsigned-return variants and call `.as_signed()`. Unsigned-offset variants often delegate to signed-offset implementations with `offsets.as_signed()` or `indices.as_signed()`.
- Direct first-faulting zero-extending loads include `svldff1ub_s16`, `svldff1ub_s32`, `svldff1uh_s32`, `svldff1ub_s64`, `svldff1uh_s64`, and `svldff1uw_s64`, with unsigned aliases `svldff1ub_u16`, `svldff1ub_u32`, `svldff1uh_u32`, `svldff1ub_u64`, `svldff1uh_u64`, and `svldff1uw_u64`.
- `svldff1*_vnum_*` wrappers implement vector-numbered first-faulting loads by computing `base.offset(svcnth()/svcntw()/svcntd() * vnum)` and then calling the corresponding base load.
- Gather index wrappers convert index scaling into byte offsets where needed. For example, `svldff1uh_gather_*base_index_*` uses `index.unchecked_shl(1)` and `svldff1uw_gather_*base_index_*` uses `index.unchecked_shl(2)`.
- `svldnf1_*`, `svldnf1sb/sh/sw_*`, and `svldnf1ub/uh/uw_*` expose non-faulting loads for native-width and sign/zero-extending forms. Unsigned forms are thin signed-form aliases plus `.as_unsigned()`.
- `svldnf1*_vnum_*` uses the same `base.offset(svcnt*() * vnum)` pattern as first-faulting loads, but delegates to non-faulting base loads.
- `svldnt1_*` exposes non-temporal loads for float, signed integer, and unsigned integer vector types. Unsigned forms delegate to signed forms via pointer/type reinterpretation and `.as_unsigned()`.
- `svldnt1_vnum_*` again performs vector-numbered address calculation before calling the base non-temporal load.
- `svlen_f32`, `svlen_f64`, `svlen_s8`, `svlen_s16`, `svlen_s32`, `svlen_s64`, `svlen_u8`, `svlen_u16`, `svlen_u32`, and `svlen_u64` ignore their vector operand and return the active vector length by calling `svcntw`, `svcntd`, `svcntb`, or `svcnth`.
- `svlsl_*` and `svlsr_*` implement logical shifts for 8/16/32/64-bit lanes. The `_m` forms call LLVM SVE shift intrinsics or signed equivalents; `_n_*` forms duplicate a scalar shift count with `svdup_n_*`; `_x` forms delegate to `_m`; `_z` forms zero inactive lanes using `svsel_*` and `svdup_n_*(0)` before calling `_m`.
- `svlsl_wide_*` and `svlsr_wide_*` use a 64-bit vector shift operand (`svuint64_t`) across narrower lane types. Signed narrow-width `_m` forms call `llvm.aarch64.sve.lsl.wide.*` or `llvm.aarch64.sve.lsr.wide.*`; unsigned forms delegate through `.as_signed()` / `.as_unsigned()`.
- `svmad_f32_*` and `svmad_f64_*` expose floating multiply-add. `_m` calls `llvm.aarch64.sve.fmad.*`; `_n` duplicates the scalar third operand; `_x` delegates to `_m`; `_z` zeroes inactive `op1` lanes before calling `_m`.
- `svmad_s8_m`, `svmad_n_s8_m`, `svmad_s8_x`, and `svmad_n_s8_x` expose the first signed integer multiply-add wrappers in this chunk. The visible signed 8-bit `_z` documentation begins at line 23921 but the function body is outside the requested range.

## Control Flow

The chunk has no loops, branches, or complex runtime control flow. It is generated as a chain of small wrappers with three common patterns:

1. Direct intrinsic bridge: declare an `unsafe extern "unadjusted"` function with an AArch64 LLVM intrinsic `link_name`, convert predicate/vector operands into the expected ABI type, call the intrinsic, and convert the result back to the public SVE vector type.
2. Alias wrapper: call a canonical signed, unsigned, `_m`, or offset form, then reinterpret the result using `.as_signed()` or `.as_unsigned()`.
3. Convenience wrapper: synthesize operands before delegating, such as duplicating scalar immediates with `svdup_n_*`, zeroing inactive lanes with `svsel_*`, or computing vector-numbered addresses with `base.offset(...)`.

Unsafe load wrappers rely on caller-side memory validity and SVE first-fault/non-faulting semantics. Safe arithmetic wrappers still contain small internal unsafe calls to LLVM intrinsics where required.

## State And Data Effects

- The wrappers do not allocate storage, mutate Rust-visible global state, or maintain local persistent state.
- First-faulting load APIs interact with architectural first-fault behavior and the first-fault register (`FFR`). The documentation warns that inactive FFR lanes can produce constrained-unpredictable result values.
- Load functions dereference calculated memory addresses for active lanes. Gather vector-base forms explicitly document that integer base lanes lack Rust pointer provenance and are similar to exposed-provenance pointer construction.
- Non-faulting loads and non-temporal loads affect memory-access behavior at the hardware level but do not mutate Rust state directly.
- Arithmetic wrappers produce vector values only. Predicated `_z` forms synthesize zeroed inactive `op1` lanes before delegating; `_m` and `_x` behavior is delegated to the underlying SVE intrinsic convention.

## Dependencies

- Public SVE vector and predicate types such as `svbool_t`, `svbool2_t`, `svbool4_t`, `svbool8_t`, `svint*_t`, `svuint*_t`, `svfloat*_t`, and raw scalable vector aliases such as `nxv2i8`, `nxv4u16`, and `nxv16i8` are defined outside this chunk.
- Conversion helpers `.sve_into()`, `.as_signed()`, `.as_unsigned()`, pointer `.as_signed()`, and `crate::intrinsics::simd::simd_cast` are required for ABI and public-type normalization.
- Address-length helpers `svcntb`, `svcnth`, `svcntw`, and `svcntd` are used by `vnum` and `svlen_*` wrappers and are defined elsewhere in the same module/file.
- Scalar duplication and selection helpers `svdup_n_*` and `svsel_*` are used by `_n` and `_z` variants and are outside this line range.
- LLVM AArch64 SVE intrinsic names are hard-coded through `#[cfg_attr(target_arch = "aarch64", link_name = "...")]`, including `llvm.aarch64.sve.ldff1.*`, `ldnf1.*`, `ldnt1.*`, `lsl.*`, `lsl.wide.*`, `lsr.*`, `lsr.wide.*`, `fmad.*`, and `mad.*`.
- Rust attributes `#[target_feature]`, `#[unstable]`, and `#[cfg_attr(test, assert_instr(...))]` tie this generated API to nightly stdarch feature gating and instruction-level tests.

## Risks And Invariants

- The wrapper matrix is highly regular; small signature or conversion mistakes can silently bind the wrong lane width, signedness, predicate width, or LLVM intrinsic.
- The `unsafe extern "unadjusted"` declarations must exactly match LLVM intrinsic ABI expectations. Predicate widths such as `svbool2_t`, `svbool4_t`, and `svbool8_t` must align with result lane widths.
- Safety docs are part of the public contract for unsafe loads. First-faulting load wrappers must preserve the FFR and constrained-unpredictable lane caveats; gather-base wrappers must preserve the provenance warning.
- `vnum` wrappers use `pointer::offset`, so the computed offset must satisfy Rust pointer offset rules despite being derived from SVE vector lengths and an `i64` `vnum`.
- Gather index wrappers use `unchecked_shl` to scale element indices. This assumes fixed scale values matching element size and relies on the intrinsic contract rather than checked Rust overflow behavior.
- `_z` arithmetic forms rely on `svsel_*` plus zero duplication to emulate zeroing inactive lanes before calling `_m`. Changing that delegation would alter inactive-lane semantics.
- Unsigned integer shift wrappers delegate through signed implementations. This is valid only as a bit reinterpretation around logical shift intrinsics; replacing it with arithmetic signed behavior would be incorrect.
- The generated docs and `assert_instr` attributes should remain synchronized with the called intrinsic family (`ldff1b/h/w`, `ldnf1`, `ldnt1`, `lsl`, `lsr`, `fmad`, `mad`).

## Unresolved Cross-Chunk References

- The chunk starts after the documentation and likely earlier sibling wrappers for `svldff1uw_gather_u64offset_s64`; the source context before line 20010 is needed to see the complete first API item.
- Several canonical first-faulting gather targets called at the start of this chunk are defined earlier, including `svldff1ub_gather_s64offset_u64`, `svldff1uh_gather_s64offset_u64`, and `svldff1uw_gather_s64offset_u64`.
- Helper APIs used throughout this range, including `svcnt*`, `svdup_n_*`, `svsel_*`, conversion traits/methods, scalable vector aliases, and predicate conversion types, are defined outside this chunk.
- The line range ends at the documentation for `svmad_s8_z`; the signed 8-bit `_z` implementation and subsequent signed/unsigned multiply-add matrix continue in the next chunk.
- The file-level module imports, generated-file provenance, feature gates, and any enclosing cfg/module structure are outside the requested range.
