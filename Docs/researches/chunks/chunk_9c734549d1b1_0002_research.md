# Chunk Research: chunk_9c734549d1b1_0002

Source path: `sources/rust/library/stdarch/crates/core_arch/src/mips/msa.rs`
Line range: 6636-15322

## Scope

This chunk covers the latter part of the public MIPS MSA intrinsic wrapper table and the first large portion of the file-local test module.

The public wrapper portion begins mid-family at `__msa_min_s_d` and runs through `__msa_xori_b` before `#[cfg(test)] mod tests` starts at line 9184. The test portion starts from addition/absolute-add wrappers and reaches `test_msa_maxi_s_w`, ending inside a commented-out `test_msa_maxi_s_d` block. Both the opening public API sequence and trailing tests continue across chunk boundaries.

## APIs

All public APIs in this slice are `pub unsafe fn __msa_*` wrappers with `#[inline]`, `#[target_feature(enable = "msa")]`, `#[unstable(feature = "stdarch_mips", issue = "111198")]`, and usually `#[cfg_attr(test, assert_instr(...))]`. They expose stable Rust-callable names for LLVM/Rust MSA extern intrinsics declared earlier in the file.

Covered vector min/mod/multiply/count/logical/pack APIs:

- Minimums: `__msa_min_s_d`, `__msa_mini_s_{b,h,w,d}`, `__msa_min_u_{b,h,w,d}`, `__msa_mini_u_{b,h,w,d}`.
- Modulo: `__msa_mod_s_{b,h,w,d}` and `__msa_mod_u_{b,h,w,d}`. Docs warn divisor lanes of zero produce unpredictable results.
- Move and multiply/subtract: `__msa_move_v`, fixed-point `__msa_msub_q_{h,w}`, rounded `__msa_msubr_q_{h,w}`, integer `__msa_msubv_{b,h,w,d}`.
- Multiply: fixed-point `__msa_mul_q_{h,w}`, rounded `__msa_mulr_q_{h,w}`, integer `__msa_mulv_{b,h,w,d}`.
- Bit counts: `__msa_nloc_{b,h,w,d}`, `__msa_nlzc_{b,h,w,d}`, `__msa_pcnt_{b,h,w,d}`.
- Logical operations: `__msa_nor_v`, `__msa_nori_b`, `__msa_or_v`, `__msa_ori_b`, `__msa_xor_v`, `__msa_xori_b`.
- Packing: `__msa_pckev_{b,h,w,d}` and `__msa_pckod_{b,h,w,d}`.

Covered saturation/shuffle/shift/store/subtract APIs:

- Saturation: `__msa_sat_s_{b,h,w,d}` and `__msa_sat_u_{b,h,w,d}` with unsigned immediate widths 3, 4, 5, and 6 bits by element size.
- Set shuffle and slide: `__msa_shf_{b,h,w}`, GPR slide `__msa_sld_{b,h,w,d}`, immediate slide `__msa_sldi_{b,h,w,d}`.
- Left shifts: `__msa_sll_{b,h,w,d}` and `__msa_slli_{b,h,w,d}`.
- Splat: GPR-indexed `__msa_splat_{b,h,w,d}` and immediate `__msa_splati_{b,h,w,d}`.
- Arithmetic right shifts: `__msa_sra_{b,h,w,d}`, `__msa_srai_{b,h,w,d}`, rounded `__msa_srar_{b,h,w,d}`, and immediate rounded `__msa_srari_{b,h,w,d}`.
- Logical right shifts: `__msa_srl_{b,h,w,d}`, `__msa_srli_{b,h,w,d}`, rounded `__msa_srlr_{b,h,w,d}`, and immediate rounded `__msa_srlri_{b,h,w,d}`.
- Stores: `__msa_st_{b,h,w,d}` write vector contents to `*mut u8` with signed immediate offsets of 10, 11, 12, and 13 bits. The halfword/word/doubleword variants also assert offset alignment by 2, 4, and 8.
- Subtracts: signed saturated `__msa_subs_s_{b,h,w,d}`, unsigned saturated `__msa_subs_u_{b,h,w,d}`, mixed signed-from-unsigned `__msa_subsus_u_{b,h,w,d}`, unsigned-to-signed saturated `__msa_subsuu_s_{b,h,w,d}`, plain `__msa_subv_{b,h,w,d}`, immediate `__msa_subvi_{b,h,w,d}`.
- Shuffle and XOR tail: `__msa_vshf_{b,h,w,d}`, `__msa_xor_v`, `__msa_xori_b`.

Immediate wrappers use const generics plus `#[rustc_legacy_const_generics(...)]` so older call syntax can still map immediates into the expected operand positions. Range checks are performed with `static_assert_uimm_bits!` or `static_assert_simm_bits!`, and some store wrappers add modular alignment checks.

The test module visible in this chunk imports `crate::core_arch::{mips::msa::*, simd::*}`, `crate::mem`, and `stdarch_test::simd_test`. Each test is an `unsafe fn` annotated `#[simd_test(enable = "msa")]`. Covered tests exercise wrappers from the earlier part of the file through the beginning of max-immediate coverage: add/adds/addv/addvi, logical and/immediate and, absolute subtract/average, bit clear/insert/select/set/zero predicates, comparisons, copy/extract, division, dot-product and dot-product add/subtract, many floating-point comparisons/arithmetic/conversions, horizontal add/subtract, interleave/insert/load/ldi, multiply-add, and max/maxi signed APIs.

## Control Flow

The wrapper functions have deliberately flat control flow. A caller enters an unsafe public wrapper, immediate arguments are compile-time checked where applicable, vector operands are reinterpreted with `mem::transmute` where the LLVM intrinsic wants a different signedness or canonical vector type, and the wrapper tail-calls the corresponding `msa_*` extern intrinsic.

There are no loops, branches, local mutable state machines, or error returns in the public API section. Semantics are delegated to the hardware instruction selected by the intrinsic and validated in tests via `assert_instr`.

The test control flow is also linear. Each test constructs SIMD input vectors, constructs an expected SIMD vector or scalar result, calls one wrapper under `unsafe`, transmutes between public MSA vector aliases and test SIMD vector types, and uses `assert_eq!`. Several tests are commented out rather than conditionally branched at runtime, with FIXME notes for known backend issues.

## State

The wrappers are stateless. They do not allocate, mutate globals, or maintain Rust-side flags. Effects are limited to:

- CPU architectural MSA behavior from the underlying intrinsic.
- Memory writes for `__msa_st_{b,h,w,d}` through the caller-provided raw pointer plus immediate offset.
- Possible architecture/control-register effects are not introduced in this chunk; related control-register APIs are only visible in tests as commented-out test stubs from earlier wrappers.

The test module owns only local vector fixtures. It relies on the test harness enabling MSA and on `mem::transmute` preserving lane layout between `simd::*` vectors and MSA vector aliases.

## Dependencies

This chunk depends on definitions outside the line range:

- MSA vector aliases such as `v16i8`, `v8i16`, `v4i32`, `v2i64`, unsigned variants, and floating variants are declared near the top of the file.
- The raw `msa_*` extern intrinsic declarations are earlier in the file; every wrapper in this chunk delegates to one of them.
- `mem::transmute`, `static_assert!`, `static_assert_uimm_bits!`, and `static_assert_simm_bits!` must be imported or macro-defined earlier.
- `assert_instr` in `cfg_attr(test, ...)` comes from stdarch test infrastructure and ties wrappers to exact MSA assembly mnemonics.
- `stdarch_test::simd_test` provides target-feature-gated execution for tests.
- LLVM/Rust backend support for MIPS MSA intrinsics and instruction selection is an external dependency; comments in tests cite backend gaps.

## Risks

- All public wrappers are unsafe and require execution only on CPUs/targets where MSA is available. The `target_feature` attribute enables codegen for the function but does not make arbitrary caller dispatch safe.
- `mem::transmute` is pervasive. Correctness depends on vector aliases having identical size, alignment, and lane ordering to the intrinsic ABI and test SIMD vector types.
- Immediate validation is compile-time only. Wrong bit-width macros or incorrect `rustc_legacy_const_generics` positions would silently target the wrong instruction operand or reject valid constants.
- `__msa_st_{b,h,w,d}` accept raw `*mut u8`; pointer validity, lifetime, aliasing, and effective address safety are entirely caller obligations. Only immediate range/alignment is checked by these wrappers.
- Modulo wrappers document unpredictable results for zero divisors but perform no lane checks.
- Some doc comments appear mechanically generated and contain typos, for example `i82i+1..2i`, `6432it`, duplicated `to`, and repeated `imm6` wording on non-6-bit shift immediates. These are documentation quality risks rather than direct codegen risks.
- The test section contains known disabled tests, including immediate signed 64-bit cases where comments say negative immediates lose sign in backend handling. Coverage gaps may hide regressions for those APIs.
- This chunk starts after earlier `min_s` wrappers and tests wrappers defined before this chunk, so local review alone cannot verify all called public APIs.

## Unresolved Cross-Chunk References

- The `__msa_min_s_{b,h,w}` wrappers immediately precede this chunk; only `__msa_min_s_d` is included here.
- The vector type definitions, extern intrinsic declarations, imports, and immediate assertion macros are all outside this chunk and must be covered by earlier chunk reports.
- The test module begins in this chunk but tests many APIs whose wrappers are earlier than line 6636.
- The chunk ends inside a commented-out `test_msa_maxi_s_d` block before `test_msa_maxi_u_b` and the rest of the tests, so later test coverage and module closure must be described by the following chunk.
- The full per-file picture needs later chunks to connect public wrappers after `__msa_xori_b` if any, and to reconcile all disabled tests and backend FIXME notes across the entire test module.
