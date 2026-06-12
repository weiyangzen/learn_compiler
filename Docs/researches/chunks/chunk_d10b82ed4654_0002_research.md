# Chunk Research: chunk_d10b82ed4654_0002

Source: `sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/mips/msa.rs`  
Line range: 7037-16161

## Scope

This chunk covers the tail of the public MIPS MSA intrinsic wrapper definitions, from `__msa_msubv_b` through `__msa_xori_b`, then enters the file's `#[cfg(test)] mod tests` block and covers tests from `test_msa_add_a_b` through the beginning of `test_msa_mul_q_w`. It is a partial view of the file: many wrappers tested here are defined in earlier chunks, while many wrappers defined in this chunk are tested after line 16161.

## APIs And Exports

The exported items in this range are `#[inline]`, `#[target_feature(enable = "msa")]`, `pub unsafe fn` wrappers over lower-level MSA intrinsic functions. Most have `#[cfg_attr(test, assert_instr(...))]` to validate the expected instruction mnemonic during tests. The wrapper names follow the public `__msa_*` convention and preserve MSA suffixes for lane width or instruction form.

The arithmetic and fixed-point multiply family starts at the chunk boundary with:

- `__msa_msubv_{b,h,w,d}`: vector multiply-and-subtract for signed integer lanes, discarding the most significant half of each multiplication result.
- `__msa_mul_q_{h,w}` and `__msa_mulr_q_{h,w}`: fixed-point multiply with non-rounded and rounded forms.
- `__msa_mulv_{b,h,w,d}`: vector integer multiply.

Bit-count and logical wrappers include:

- `__msa_nloc_{b,h,w,d}` and `__msa_nlzc_{b,h,w,d}` for leading one/zero counts.
- `__msa_nor_v`, `__msa_or_v`, and `__msa_xor_v` operating on `v16u8`.
- Immediate byte logical wrappers `__msa_nori_b`, `__msa_ori_b`, and `__msa_xori_b`, each requiring a constant 8-bit immediate.

Packing, population count, and saturation wrappers include:

- `__msa_pckev_{b,h,w,d}` and `__msa_pckod_{b,h,w,d}` for even/odd lane packing.
- `__msa_pcnt_{b,h,w,d}` for per-lane population count.
- `__msa_sat_s_{b,h,w,d}` and `__msa_sat_u_{b,h,w,d}` for signed and unsigned immediate saturation with lane-width-specific immediate sizes.

Shuffle, slide, splat, and shift wrappers include:

- `__msa_shf_{b,h,w}` for immediate set shuffles. No `__msa_shf_d` appears in this chunk.
- `__msa_sld_{b,h,w,d}` for GPR-controlled column slides, plus `__msa_sldi_{b,h,w,d}` for immediate slides.
- `__msa_sll_{b,h,w,d}` and `__msa_slli_{b,h,w,d}` for left shifts.
- `__msa_splat_{b,h,w,d}` for GPR-selected lane splats, plus `__msa_splati_{b,h,w,d}` for immediate lane splats.
- `__msa_sra`, `__msa_srar`, `__msa_srl`, and `__msa_srlr` families, each with vector and immediate forms across byte, halfword, word, and doubleword lanes.

Memory and subtract wrappers include:

- `__msa_st_{b,h,w,d}` storing vector contents through a raw `*mut u8` base pointer plus a constant signed immediate offset.
- `__msa_subs_s_{b,h,w,d}` and `__msa_subs_u_{b,h,w,d}` for signed and unsigned saturated subtract.
- `__msa_subsus_u_{b,h,w,d}` for signed-from-unsigned subtraction with unsigned saturation.
- `__msa_subsuu_s_{b,h,w,d}` for unsigned subtraction with signed saturation.
- `__msa_subv_{b,h,w,d}` and `__msa_subvi_{b,h,w,d}` for normal vector and immediate subtract.

The chunk ends the public wrapper section with:

- `__msa_vshf_{b,h,w,d}` for vector data-preserving shuffle.
- `__msa_xor_v` and `__msa_xori_b`.

The test module begins at line 9235. It imports `crate::core_arch::{mips::msa::*, simd::*}`, `crate::mem`, `std::{f32, f64}`, and `stdarch_test::simd_test`. Tests covered here validate a broad prefix of the file's MSA API surface, including add, saturated add, bit operations, comparisons, copy/extract, division/modulo, dot products, floating-point arithmetic and predicates, interleaving, insertion, loads/immediates, min/max, and multiply-subtract/multiply forms through `mul_q_w`.

## Control Flow

The wrapper control flow is intentionally flat. Non-immediate wrappers perform one intrinsic call and return the result. Many binary or ternary wrappers convert one operand with `mem::transmute` to match the lower-level intrinsic signature, for example passing a typed vector argument as the representation expected by `msa_*`.

Immediate wrappers all follow the same compile-time dispatch pattern:

1. `#[rustc_args_required_const(N)]` marks the immediate argument position as requiring a constant.
2. A local `macro_rules! call` captures the non-immediate operands.
3. The wrapper invokes a lane-width-specific `constify_imm*` macro, such as `constify_imm8!`, `constify_imm5!`, `constify_imm1!`, or signed-offset forms like `constify_imm_s10!`.
4. The selected macro expansion calls the matching lower-level `msa_*` intrinsic with a literal immediate.

This range has no loops, branches, allocation, or shared mutable state in production wrappers. The only stateful side effect is in `__msa_st_{b,h,w,d}`, which writes vector data to the caller-provided memory address plus the immediate offset.

Test control flow is also repetitive. Each `#[simd_test(enable = "msa")]` function constructs SIMD vectors, computes an expected vector or scalar result, invokes the public `__msa_*` wrapper inside an unsafe test, transmutes between public wrapper vector types and test SIMD helper types, and asserts equality. Some tests are commented out rather than conditionally skipped where compiler/backend behavior or missing support is known.

## State And Safety

The wrappers are all `unsafe` because they expose target-specific MSA instructions and depend on `#[target_feature(enable = "msa")]`. Callers must ensure execution on hardware/runtime contexts where MSA is available, or call them only through appropriate target-feature dispatch.

State is not stored between calls. All vector wrappers are value-in/value-out except stores. The store wrappers accept raw `*mut u8`; pointer validity, alignment if required by the backend/instruction, object bounds for the 16-byte vector store, and offset correctness are the caller's responsibility.

`mem::transmute` is central to the implementation and tests. It assumes same-size and compatible vector representations across signed/unsigned or intrinsic/test vector types. This is common in `core_arch`, but it means type layout and ABI changes outside this chunk can break correctness without changing local control flow.

Immediate arguments are protected by both rustc const-argument attributes and `constify_*` macros. The macro families are not defined in this chunk, so range enforcement and diagnostics for invalid immediates are cross-chunk dependencies.

The tests depend on exact vector equality. For floating-point operations this can be fragile for reciprocal, reciprocal-square-root, division, and conversion results if backend codegen, target flags, or hardware rounding behavior differ. The tests also include NaN predicate cases and expect integer masks such as `-1`/`0`.

## Dependencies

Local dependencies visible from this chunk:

- Public vector aliases such as `v16i8`, `v8i16`, `v4i32`, `v2i64`, unsigned variants, and float-related vectors are defined earlier in the file or module tree.
- Lower-level intrinsic functions named `msa_*` are required for every wrapper and are defined outside this visible slice, likely as platform intrinsics or private wrappers earlier in the same module.
- `mem::transmute` is used in both wrappers and tests.
- `constify_imm1!`, `constify_imm2!`, `constify_imm3!`, `constify_imm4!`, `constify_imm5!`, `constify_imm6!`, `constify_imm8!`, and signed offset macros `constify_imm_s10!` through `constify_imm_s13!` are referenced but not defined here.
- `#[rustc_args_required_const]`, `#[target_feature(enable = "msa")]`, and `#[cfg_attr(test, assert_instr(...))]` rely on compiler/stdarch infrastructure outside this chunk.
- The test module depends on `stdarch_test::simd_test`, `crate::core_arch::simd::*` lane constructors such as `i8x16::new`, `u32x4::new`, `f32x4::new`, and the public MSA wrappers imported with `mips::msa::*`.

## Test Coverage Visible In This Chunk

The visible tests validate a large prefix of the MSA API, not just the wrappers defined in this chunk. This matters for chunk merging: the test module begins here and its order restarts from `test_msa_add_a_b`, covering APIs from earlier chunks before reaching functions exported in this chunk.

Covered categories include:

- Integer arithmetic: add, saturated add, absolute subtract, average, rounded average, subtract variants, divide, modulo, dot product, horizontal add/subtract, min/max, and multiply-add/subtract.
- Bit and logical operations: and, immediate and, bit clear/set/negate/insert/select, branch-condition-style zero/nonzero tests, logical masks, and move.
- Comparisons and copies: signed/unsigned comparisons, immediate comparisons, copy/extract signed and unsigned lanes.
- Floating-point operations: arithmetic, comparisons including ordered/unordered and NaN cases, class, conversion between integer/floating/fixed-point forms, reciprocal, reciprocal square root, sqrt, log2, exp2 scaling, truncation, rounding, min/max absolute variants, and fused multiply-add/subtract.
- Lane movement and memory: fill, interleave families, insert/insve, loads, and immediate load.
- Chunk-ending tests reach `test_msa_msubv_{b,h,w,d}`, `test_msa_mul_q_h`, and begin `test_msa_mul_q_w`.

Commented-out tests identify unresolved or unsupported cases: `ceqi_d`, `cfcmsa`, `clei_s_d`, `clti_s_d`, `ctcmsa`, 16-bit float extraction tests, `ldi_d` due to a noted LLVM sign issue, and several immediate min/max signed 64-bit cases. These comments are significant test-gap and backend-risk signals.

## Risks

Immediate argument metadata must remain synchronized across three places: the public parameter name/documentation, `#[rustc_args_required_const]` index, and the `constify_imm*` macro width. A wrong width or index would produce bad codegen or allow invalid immediates. The chunk shows many such wrappers, increasing copy/paste risk.

Some `assert_instr` attributes appear to use immediate field names that differ from wrapper parameter names, for example saturation wrappers using attributes such as `imm4 = 0b111` for byte saturation or `imm2 = 0b11111` for word saturation. This may be an `assert_instr` convention, but it is a review point because the wrapper itself uses `imm3`, `imm5`, or `imm6` and the constify macro matching those names.

The documentation comments contain copy/paste defects visible in this chunk, such as malformed text around shuffle element ranges, repeated `imm6` wording for smaller logical rounded shifts, and a `6432it` typo in `subsus_u.w`. These do not affect generated code but can mislead users of unstable architecture intrinsics.

The store wrappers expose raw memory writes with signed immediate offsets. Tests for loads are visible in this chunk, but store tests are not visible before line 16161. Store behavior and safety coverage may be in a later chunk or absent.

Many tests use exact floating-point constants for operations that may vary by backend precision, rounding mode, or target behavior. The comments around SIGFPE behavior and disabled 16-bit float cases show known gaps.

The chunk boundary cuts through `test_msa_mul_q_w`; its assertion and expected result are not fully visible here. Any per-file synthesis must merge the following chunk to avoid treating the test as incomplete source-level evidence.

## Unresolved Cross-Chunk References

Definitions before this chunk are needed for vector type aliases, imports, lower-level `msa_*` functions, `constify_*` macros, and the many public wrappers tested between lines 9235 and 14894.

The public wrappers defined in this chunk from `__msa_msubv_*` onward mostly have their tests later in this chunk or later chunks. In particular, tests for wrappers after `__msa_mul_q_w` are outside the visible range.

The `#[cfg(test)] mod tests` block starts in this chunk but does not end here. Later chunks are required to capture the rest of the test module, including the completion of `test_msa_mul_q_w` and tests for subsequent wrapper families.

The lower-level intrinsic declarations and target-specific codegen mapping are outside the visible range. This chunk can confirm wrapper-to-intrinsic naming and argument forwarding patterns, but not intrinsic implementation correctness.

The commented FIXME items reference backend limitations and missing features that require context from earlier or later source, compiler issue history, or target test infrastructure to decide whether they are still current.
