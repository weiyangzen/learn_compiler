# Chunk Research: chunk_1677ce844622_0003

Source: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve2/generated.rs`
Line range: 10212-15880

## Scope

This chunk is part of the generated AArch64 SVE2 intrinsic wrapper table. It starts inside the previously opened `svmul_lane_s16` definition: lines 10212-10214 close that function by calling `_svmul_lane_s16(op1, op2, IMM_INDEX)`. It then defines 468 public wrapper functions from `svmul_lane_s32` through `svqsubr_s16_z`, and ends on attributes for `svqsubr_n_s16_z`; that function body begins after this chunk.

All complete APIs in this range are `#[inline]`, `#[target_feature(enable = "sve,sve2")]` except SVE2 AES polynomial long multiply pair/long wrappers, which require `#[target_feature(enable = "sve,sve2,sve2-aes")]`. Every public wrapper is gated by `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]` and uses `#[cfg_attr(test, assert_instr(...))]` to bind expected instruction selection in tests.

## API Families

- Multiply lane: `svmul_lane_s32/s64/u16/u32/u64`; `svmul_lane_s16` is only closed in this chunk. Signed variants bind directly to `llvm.aarch64.sve.mul.lane.*`; unsigned variants reinterpret inputs through `as_signed()` and return through `as_unsigned()`.
- Multiply long bottom/top: `svmullb_*`, `svmullt_*`, including lane, vector, `_n_`, signed, and unsigned variants. Signed bottom/top wrappers map to `smullb/smullt`; unsigned wrappers map to `umullb/umullt` or call the signed wrapper via reinterpretation depending on variant.
- Bitwise select and matching: `svnbsl_*` for signed/unsigned integer widths, including `_n_` scalar forms; `svnmatch_s8/s16/u8/u16` returning `svbool_t`.
- Polynomial multiply: `svpmul_u8` and `_n_` scalar form; polynomial long bottom/top pair and long forms `svpmullb_*` and `svpmullt_*`, all requiring `sve2-aes`. The long non-pair u16/u64 forms use `crate::intrinsics::transmute_unchecked` on pair results.
- Saturating unary operations: `svqabs_s{8,16,32,64}_{m,x,z}` and `svqneg_s{8,16,32,64}_{m,x,z}`.
- Saturating arithmetic: signed and unsigned `svqadd_*`, `svqsub_*`, and signed `svqsubr_*` variants in `_m`, `_x`, `_z`, and scalar `_n_` forms. The chunk includes `svqsubr_s8` and `svqsubr_s16` variants, but the next chunk continues `svqsubr_n_s16_z` and wider widths.
- Saturating complex arithmetic: `svqcadd_*` with rotate immediate `IMM_ROT90`; `svqrdcmlah_*` vector and lane forms with rotation immediates.
- Saturating doubling multiply families: `svqdmlalb`, `svqdmlalbt`, `svqdmlalt`, `svqdmlslb`, `svqdmlslbt`, `svqdmlslt`, `svqdmulh`, `svqdmullb`, `svqdmullt`, `svqrdmlah`, `svqrdmlsh`, and `svqrdmulh`, with lane/vector/scalar forms where supported.
- Saturating shift families: `svqrshl_*` signed/unsigned, `svqrshrnb/nt`, `svqrshrunb/nt`, `svqshl_*` signed/unsigned, `svqshlu_*`, `svqshrnb/nt`, and `svqshrunb/nt`, including immediate-narrow forms with const-generic `IMM2`.

## Control Flow

The wrappers are straight-line generated glue. Direct intrinsic wrappers declare an `unsafe extern "unadjusted"` function with an LLVM `link_name`, then immediately call it inside a small `unsafe` block. There is no runtime branching, looping, heap allocation, or local mutable state.

The main control-flow patterns are:

- `_n_` scalar overloads duplicate scalar operands with `svdup_n_*` and delegate to the corresponding vector overload.
- Unsigned overloads often reinterpret unsigned vectors with `.as_signed()` to call LLVM intrinsics that use signed Rust vector ABI types, then convert the result back with `.as_unsigned()`.
- Predicate `_m` overloads call the intrinsic with the supplied predicate; for element widths above 8 bits they convert `svbool_t` to `svbool8_t`, `svbool4_t`, or `svbool2_t` with `.sve_into()`.
- Predicate `_x` overloads generally delegate to `_m` unchanged. For unary `svqabs`/`svqneg`, `_x` passes the operand as the inactive value.
- Predicate `_z` overloads synthesize zeroing behavior by selecting `op1` under `pg` and zero otherwise using `svsel_*` plus `svdup_n_*(0)`, then delegate to `_m`; unary `_z` forms pass a zero inactive vector.
- Lane and immediate forms validate const generics with `static_assert_range!` before passing the immediate to LLVM.

## State And Invariants

There is no persistent state in this chunk. Correctness depends on compile-time invariants:

- Lane immediates use width-specific ranges: 16-bit lanes usually `0..=7`, 32-bit lanes `0..=3`, and 64-bit lanes `0..=1`; widening lane operations from 16-bit to 32-bit use `0..=7`, from 32-bit to 64-bit use `0..=3`.
- Narrow shift immediates use source-width bounds: `1..=8`, `1..=16`, or `1..=32` for 16/32/64-bit source vectors.
- `svqshlu_n_*` uses left-shift immediate ranges starting at zero: `0..=7`, `0..=15`, `0..=31`, `0..=63`.
- Predicate representation must match element width when binding to LLVM (`svbool_t` for 8-bit lanes, narrower predicate vector types for wider lanes).
- Public functions require callers to execute on targets where the declared `target_feature` set is available.

## Dependencies

This generated code depends on type aliases and helper methods defined elsewhere in `core_arch` for `svint*_t`, `svuint*_t`, `svbool_t`, `svbool{2,4,8}_t`, `.as_signed()`, `.as_unsigned()`, and `.sve_into()`. It also depends on helper intrinsics/wrappers such as `svdup_n_*` and `svsel_*`, which are defined in other parts of the same generated module or adjacent chunks.

The direct backend dependency is LLVM's AArch64 SVE intrinsic namespace, including `llvm.aarch64.sve.*` entries for `mul.lane`, `smullb/t`, `umullb/t`, `nbsl`, `nmatch`, `pmul`, `pmullb/t.pair`, `sqabs`, `sqadd`, `uqadd`, `sqcadd`, `sqdmlal*`, `sqdmlsl*`, `sqdmulh`, `sqdmull*`, `sqneg`, `sqrdcmlah`, `sqrdmlah`, `sqrdmlsh`, `sqrdmulh`, `sqrshl`, `uqrshl`, `sqrshr*`, `uqrshr*`, `sqrshrun*`, `sqshl`, `uqshl`, `sqshlu`, `sqshr*`, `uqshr*`, `sqshrun*`, `sqsub`, `uqsub`, and `sqsubr`.

Macros/attributes referenced here include `static_assert_range!`, `assert_instr`, `target_feature`, `cfg_attr`, and the unstable `stdarch_aarch64_sve` feature gate.

## Risks

- Generated ABI signatures must exactly match LLVM intrinsic signatures. A wrong vector width, predicate width, or return type would compile into incorrect calls or fail during codegen.
- Unsigned wrappers intentionally call signed-typed externs and reinterpret results. This is expected for many LLVM SVE integer intrinsics, but it is sensitive to type layout invariants in the surrounding SVE vector definitions.
- `transmute_unchecked` in polynomial long non-pair wrappers relies on pair-result bit layout matching the wider return vector type; the safety argument is not local to this chunk.
- `_z` forms rely on `svsel_*` to zero inactive lanes before invoking `_m`. If a backend intrinsic's inactive-lane semantics differ from the expected ACLE model, the wrapper-level masking is the only visible guard.
- Const generic bounds are enforced by `static_assert_range!`; any bug in that macro would affect all immediate and lane wrappers.
- Test attributes sometimes include `not(target_env = "msvc")` for top/bottom multiply-long cases, so instruction assertion coverage is platform-conditional.

## Unresolved Cross-Chunk References

- `svmul_lane_s16` begins before this chunk and is only closed at lines 10212-10214.
- `svqsubr_n_s16_z` has documentation and attributes in this chunk at lines 15876-15880, but its `pub fn` signature and body begin after line 15880.
- Wider `svqsubr` variants, starting with `svqsubr_s32_m`, continue after this chunk.
- Definitions for `svdup_n_*`, `svsel_*`, vector/predicate types, conversion helpers, and `static_assert_range!` are outside this chunk.
