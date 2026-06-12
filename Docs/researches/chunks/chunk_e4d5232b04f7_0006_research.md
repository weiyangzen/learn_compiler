# Chunk Research: chunk_e4d5232b04f7_0006

Source: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve/generated.rs`
Line range: 23922-29514

## Scope

This chunk is a generated Rust `core_arch` AArch64 SVE intrinsic segment. It exports 550 `pub fn` wrappers for arithmetic, reduction, predicate, and matrix multiply intrinsics. The range starts in the middle of the `svmad_s8` group at `svmad_s8_z` and ends in the middle of the `svnmad_f64` group after `svnmad_n_f64_x`; the remaining `svnmad_f64_z` wrapper begins at the boundary but is outside this chunk.

Every visible public function is annotated with `#[inline]`, `#[target_feature(enable = "sve")]`, and `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]`. Most functions also carry Arm documentation links and `#[cfg_attr(test, assert_instr(...))]` expectations tying Rust wrappers to expected SVE instructions.

## APIs

The exported API families visible in this range are:

- `svmad_*`: multiply-add, multiplicand-first variants for signed and unsigned integer vectors. The chunk contains `svmad_s8_z` and `svmad_n_s8_z` only for 8-bit signed because `_m`/`_x` are in the previous chunk, then complete signed 16/32/64 and unsigned 8/16/32/64 `_m`, `_x`, `_z`, and `_n_*` forms.
- `svmax_*`, `svmaxnm_*`, `svmaxv_*`, and `svmaxnmv_*`: vector maximum, floating maximum-number, and scalar reductions over `f32`, `f64`, signed integers, and unsigned integers.
- `svmin_*`, `svminnm_*`, `svminv_*`, and `svminnmv_*`: vector minimum, floating minimum-number, and scalar reductions over the same type set.
- `svmla_*` and `svmls_*`: multiply-add and multiply-subtract families. These include floating and integer vector/scalar immediate forms, unsigned wrappers via signed reinterpretation, and `svmla_lane_f32/f64` plus `svmls_lane_f32/f64` const-immediate lane forms.
- `svmmla_f32`, `svmmla_f64`, `svmmla_s32`, and `svmmla_u32`: matrix multiply-accumulate wrappers mapping directly to SVE MMLA LLVM intrinsics.
- `svmov_b_z`: predicate move under a predicate, implemented through `svsel_b`.
- `svmsb_*`: multiply-subtract, multiplicand-first wrappers for floating, signed integer, and unsigned integer vectors.
- `svmul_*`, `svmulh_*`, and `svmulx_*`: multiply, high-half multiply for signed/unsigned integers, and floating extended multiply.
- `svnand_b_z`: predicate bitwise NAND under zeroing predicate semantics.
- `svneg_*`: floating and signed integer negate wrappers with `_m`, `_x`, and `_z` inactive-lane variants.
- `svnmad_f32_*` and partial `svnmad_f64_*`: negated multiply-add, multiplicand-first floating wrappers. `svnmad_f64_z` and later forms are cross-chunk.

The wrappers use SVE vector types such as `svbool_t`, `svbool2_t`, `svbool4_t`, `svbool8_t`, `svint*_t`, `svuint*_t`, and `svfloat*_t`, plus Rust scalar types for `_n_` forms. Public scalar reductions return plain Rust scalars like `i8`, `u64`, `f32`, or `f64`.

## Control Flow

There is no data-dependent runtime branching in this chunk. Control flow is a generated wrapper graph:

1. Base `_m` wrappers declare an `unsafe extern "unadjusted"` LLVM intrinsic symbol with a `#[cfg_attr(target_arch = "aarch64", link_name = "...")]` and call it in an `unsafe` block.
2. `_n_` wrappers duplicate scalar operands into SVE vectors with `svdup_n_*` and delegate to the vector form.
3. `_x` wrappers generally delegate to `_m` with the same operands. For inactive lanes, this exposes architectural don't-care/merge behavior through the underlying intrinsic or through the selected active operand.
4. `_z` wrappers zero inactive lanes by applying `svsel_*` to `op1` with an all-zero vector before delegating to `_m`.
5. Unsigned integer wrappers often reinterpret inputs with `.as_signed()`, call the corresponding signed intrinsic or signed LLVM vector operation, and convert back with `.as_unsigned()`.
6. Reduction wrappers call reduction LLVM intrinsics directly and return scalar values.
7. Lane wrappers use `static_assert_range!` on `IMM_INDEX`, then pass the const immediate to the LLVM lane intrinsic.

The predicate conversion pattern depends on element width. For 8-bit lane predicates the public `svbool_t` is often passed directly; for wider lanes the wrappers use `pg.sve_into()` to produce `svbool8_t`, `svbool4_t`, or `svbool2_t`.

## State

This chunk has no mutable local or global state. Its observable state is compile-time API surface and generated linkage metadata:

- Public Rust function names and signatures define the SVE intrinsic API exposed to users of unstable `stdarch_aarch64_sve`.
- `#[target_feature(enable = "sve")]` is part of the call contract: callers must satisfy SVE availability rules.
- LLVM `link_name` strings encode the true backend dependency, for example `llvm.aarch64.sve.mad.nxv8i16`, `llvm.aarch64.sve.fmax.nxv4f32`, `llvm.aarch64.sve.fmla.lane.nxv4f32`, high multiply families such as `llvm.aarch64.sve.umulh.nxv16i8`, and `llvm.aarch64.sve.fnmad.nxv2f64`.
- `assert_instr` attributes encode test expectations for instruction selection, including `mad`, `fmax`, `smax`, `umax`, `fmaxnm`, `fmaxv`, `smaxv`, `umaxv`, `fmin`, `smin`, `umin`, `fminnm`, `fminv`, `sminv`, `uminv`, `fmla`, `mla`, `fmls`, `mls`, `fmmla`, `smmla`, `ummla`, `mov`, `fmsb`, `msb`, `fmul`, `mul`, `smulh`, `umulh`, `fmulx`, `nand`, `fneg`, `neg`, and `fnmad`.

The generated code relies on SVE vector values being opaque architecture vector values; aside from signed/unsigned reinterpretation and scalar duplication, it does not store or inspect lanes.

## Dependencies

This chunk depends on surrounding definitions in the same module or generated file:

- Type aliases/newtypes for `svbool_t`, element-width predicate types, signed/unsigned integer vectors, and floating vectors.
- Helper methods and conversions such as `sve_into()`, `.as_signed()`, and `.as_unsigned()`.
- Existing intrinsic wrappers referenced but not defined in this chunk, especially previous-chunk `svmad_s8_m` and `svmad_s8_x`.
- Duplication and selection helpers such as `svdup_n_s8`, `svdup_n_u64`, `svdup_n_f32`, `svsel_s32`, `svsel_u16`, `svsel_f64`, and `svsel_b`.
- The `static_assert_range!` macro used by lane-immediate APIs.
- The Rust compiler backend's support for `extern "unadjusted"` and the named LLVM AArch64 SVE intrinsics.

The Arm documentation URLs embedded in `#[doc]` attributes are external documentation dependencies for API semantics, but they are not used at compile time.

## Risks And Edge Cases

- The chunk boundaries cut through API families. `svmad_s8_z` delegates to `svmad_s8_m`, which is not visible here; the end of the chunk exposes the docs and header for `svnmad_f64_z` but not the function body.
- Wrapper correctness is highly dependent on exact operand ordering. Families with similar names differ semantically: `svmad` is multiplicand-first, `svmla` is addend-first, `svmls` is minuend-first, `svmsb` is multiplicand-first subtract, and `svnmad` is negated multiply-add.
- `_z` forms zero inactive lanes by zeroing `op1` before the operation. This is correct for these generated forms but easy to misread as masking the final result after computation.
- Unsigned wrappers that route through signed vectors rely on bit-preserving reinterpretation and equivalent LLVM instruction behavior for the operation family. This is expected for many arithmetic and bit-pattern operations, but signed versus unsigned maximum/minimum and high multiply use separate LLVM intrinsics where required.
- Floating `max/min` and `maxnm/minnm` differ in NaN handling. The wrapper names and LLVM intrinsic names must remain aligned, or behavior changes without a Rust type-system signal.
- Lane forms use narrow compile-time immediate ranges: `0..=3` for `f32`, `0..=1` for `f64`. Invalid constants should fail at compile time via `static_assert_range!`.
- Reduction wrappers collapse vector state into Rust scalars and pass predicates to LLVM reductions. Behavior for empty predicates or inactive lanes is determined by the target intrinsic semantics and not reimplemented here.
- The generated `assert_instr` attributes are valuable but can be brittle when LLVM instruction selection changes while preserving semantics.

## Unresolved Cross-Chunk References

- The beginning of the file contains imports, type definitions, helper traits, feature gates, and generation context not visible in this chunk.
- Previous lines define the missing start of the `svmad_s8` family, including `svmad_s8_m` and probably `svmad_n_s8_m`/`svmad_s8_x` wrappers used by this chunk.
- Later lines complete `svnmad_f64_z` and continue into subsequent generated intrinsic families.
- Implementations of `svdup_n_*`, `svsel_*`, `sve_into`, signed/unsigned reinterpretation methods, and `static_assert_range!` must be researched in other chunks or modules to fully validate safety and typing.
- Backend definitions for all `llvm.aarch64.sve.*` names are outside the Rust source and must be validated against LLVM/Arm SVE intrinsic contracts.
