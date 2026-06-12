# Chunk Research: chunk_c7f9c0e99190_0001

Source path: `sources/rust/library/stdarch/crates/core_arch/src/loongarch64/lsx/tests.rs`  
Line range: 1-8959

## Scope Summary

This chunk is the first and largest portion of an automatically generated Rust test source for LoongArch LSX intrinsics. The header states that the file is generated and points maintainers to `crates/stdarch-gen-loongarch/README.md`. The visible range imports LoongArch64 intrinsic APIs and portable SIMD vector constructors from `crate::core_arch::{loongarch64::*, simd::*}`, imports `crate::mem::transmute`, uses `std::hint::black_box`, and uses the `stdarch_test::simd_test` procedural test attribute.

The chunk contains 678 `unsafe fn test_lsx_*` test entries by function start. All are annotated with `#[simd_test(enable = "lsx")]`, so each test is gated to run with LSX enabled. Most tests are fully visible and follow a generated one-intrinsic-per-test pattern. The chunk ends inside `test_lsx_vfcmp_cle_s`, after the visible `transmute(lsx_vfcmp_cle_s(` call and before the full call arguments and assertion close are visible.

## APIs And Test Surface

The visible test functions exercise LSX intrinsics whose Rust symbols use the `lsx_*` naming convention. These are not public APIs exported by this file; they are generated test entry points that validate public/unstable core architecture intrinsics.

Major covered intrinsic families include:

- Shift, rotate, and rounding shift families: `vsll`, `vslli`, `vsra`, `vsrai`, `vsrar`, `vsrari`, `vsrl`, `vsrli`, `vsrlr`, `vsrlri`, `vrotr`, `vrotri`, and many narrowing/rounding/saturating forms such as `vsrlni`, `vsrlrni`, `vsrani`, `vsrarni`, `vssrlni`, `vssrlrni`, `vssrani`, and `vssrarni`.
- Bit operations: `vbitclr`, `vbitclri`, `vbitset`, `vbitseti`, `vbitrev`, `vbitrevi`, `vand_v`, `vandi_b`, `vor_v`, `vori_b`, `vnor_v`, `vnori_b`, `vxor_v`, `vxori_b`, `vandn_v`, `vorn_v`, `vbitsel_v`, `vbitseli_b`, `vpcnt`, `vclo`, and `vclz`.
- Integer arithmetic and comparisons: `vadd`, `vaddi`, `vsub`, `vsubi`, signed/unsigned `vmax`/`vmin`, immediate compare variants, `vseq`, `vslt`, `vsle`, `vsat`, `vadda`, saturating add/sub, average/rounded average, absolute difference, multiply/add/subtract, division, modulo, high multiply, widening add/sub/mul, and quadword add/sub/mul variants.
- Vector permutation and lane movement: `vreplve`, `vreplvei`, `vreplgr2vr`, `vpickev`, `vpickod`, `vilvh`, `vilvl`, `vpackev`, `vpackod`, `vshuf_h`, `vshuf_w`, `vshuf_d`, `vshuf4i_b/h/w/d`, `vpermi_w`, and the start of byte shuffle coverage later in the file.
- Scalar/vector extraction and insertion: `vpickve2gr_*`, unsigned extraction variants, `vinsgr2vr_*`, `vextrins_*`, and mask-producing tests such as `vmskltz_*`, `vmskgez_b`, and `vmsknz_b`.
- Floating-point operations and conversions: `vfadd`, `vfsub`, `vfmul`, `vfdiv`, `vfmadd`, `vfmsub`, `vfnmadd`, `vfnmsub`, min/max including absolute forms, classification, sqrt/reciprocal/estimate/rsqrt/logb/frint variants, half/single/double conversions, integer conversion/rounding families, and the first floating compare functions `vfcmp_caf_*`, `vfcmp_ceq_*`, `vfcmp_cle_d`, and partial `vfcmp_cle_s`.
- Memory and branch-like predicates: `vld`, `vst`, `vldx`, `vstx`, `vldrepl_*`, `vstelm_*`, `bnz_*`, and `bz_*`.

Immediate-operand intrinsics are called through const generics, for example `lsx_vslli_h::<6>`, `lsx_vbitseti_d::<27>`, `lsx_vshuf4i_d::<153>`, `lsx_vbsrl_v::<7>`, `lsx_vextrins_w::<57>`, `lsx_vldi::<3692>`, and many signed immediate cases such as `lsx_vmaxi_b::<-2>` and `lsx_vmini_b::<-14>`.

## Control Flow

Each visible test has straight-line control flow:

1. Construct one or more fixed input vectors or memory arrays with deterministic literal values.
2. Construct an expected result, usually as `i64x2` so the whole 128-bit vector can be compared by bit pattern.
3. Call one LSX intrinsic under `black_box` inputs to discourage constant folding or over-optimization.
4. Convert input vectors and returned intrinsic vectors with `transmute` so different vector element types can be interpreted as the intrinsic argument/result ABI types.
5. Compare the expected and actual value with `assert_eq!`.

There are no loops, helper functions, branches, trait implementations, modules, or local macros in this chunk. Test harness control is delegated entirely to `#[simd_test(enable = "lsx")]`.

Memory tests have a slightly different straight-line pattern. `vld` and `vldx` read from fixed stack arrays through raw pointers. `vst`, `vstx`, and `vstelm_*` mutate stack arrays through `as_mut_ptr()` and then compare the mutated array as a 128-bit bit pattern via `transmute`.

Predicate tests such as `lsx_bnz_*` and `lsx_bz_*` compare the intrinsic return to an `i32` value rather than `i64x2`.

## State And Data

The chunk has no global mutable state and no persistent local state across tests. All values are per-test stack locals:

- SIMD vector inputs such as `i8x16`, `i16x8`, `i32x4`, `i64x2`, `u8x16`, `u16x8`, `u32x4`, and `u64x2`.
- Floating-point test bit patterns represented as unsigned integer vectors (`u32x4` for single precision and `u64x2` for double precision), preserving exact IEEE encodings while avoiding decimal float formatting ambiguity.
- Expected outputs mostly represented as `i64x2`, even when the semantic lane type differs, to validate raw vector bits.
- Temporary mutable output arrays in store and store-element tests.

The only mutation visible is confined to local stack arrays passed to store intrinsics. There is no shared state, no allocation, and no I/O.

## Dependencies

The chunk depends on:

- `crate::core_arch::loongarch64::*` for the LSX intrinsic functions under test.
- `crate::core_arch::simd::*` for fixed-size SIMD vector constructors and vector types.
- `crate::mem::transmute` for unchecked bit reinterpretation between SIMD types, arrays, and scalar results.
- `std::hint::black_box` to keep intrinsic calls from being trivially folded away by the optimizer.
- `stdarch_test::simd_test`, which provides the target-feature-aware test harness and enables the `"lsx"` feature for each test.
- The generated source contract described by `crates/stdarch-gen-loongarch/README.md`, because edits should be made in the generator rather than this file.

## Risks And Maintenance Notes

- The file is generated; hand edits in this chunk are likely to be overwritten and may diverge from the generator.
- Every test function is `unsafe` because it directly exercises architecture intrinsics, raw pointers, and `transmute`. Type/size mismatches in vector or array transmutation would be undefined behavior or compile-time failures depending on the mismatch.
- Expected values are opaque literal bit patterns. They provide strong regression checks for exact lowering but make semantic review difficult without consulting the generator or the LoongArch LSX ISA reference.
- Const-generic immediates must remain in the valid range required by each intrinsic. The test source relies on compile-time checking of these immediate arguments.
- Store/load tests pass raw pointers to stack arrays. The visible offsets are zero in this chunk, but the correctness still depends on intrinsic alignment/offset semantics and the stack arrays being large enough for the accessed width.
- Floating-point tests compare exact bit patterns. This is appropriate for intrinsic lowering tests, but it is sensitive to target semantics for NaNs, rounding modes, signed zeros, and fused operations.
- The `black_box(transmute(...))` pattern is intentionally repetitive. Refactoring it into helpers could change optimization behavior or obscure generated one-to-one intrinsic coverage.

## Unresolved Cross-Chunk References

- The chunk ends at line 8959 inside `test_lsx_vfcmp_cle_s`; the remainder of that intrinsic call, assertion, and function body is in the next chunk.
- Additional floating compare families after `vfcmp_cle_s` are visible only by looking beyond this chunk, so whole-file coverage for `vfcmp_*` cannot be confirmed from this chunk alone.
- The generator README and the intrinsic definitions in `core_arch::loongarch64` are referenced but not part of this chunk, so the source of literal test vectors and the exact intrinsic contracts remain external.
- Because this is an oversized-file chunk report, final conclusions about full-file ordering, complete generated coverage, and merged per-file research should be made only after later chunks are reconciled.
