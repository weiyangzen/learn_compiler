# Chunk Research: chunk_bca8304e3501_0001

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve/generated.rs`  
Line range: 1-5580

## Scope

This chunk is the opening slice of the generated Rust `core_arch` AArch64 SVE intrinsic bindings. It starts with the generated-file warning, test-only `assert_instr` import, module imports from `super::*` and `crate::core_arch::arch::aarch64::*`, then defines the first 527 public wrapper functions.

The covered API families run from `svabd_*` through the beginning of `svcmpgt_wide_*`. They include absolute difference/value, absolute floating compares, add and add reductions, vector address calculations, bitwise and/bic plus boolean break helpers, arithmetic shifts including immediate divide shifts, complex add/multiply-add helpers, conditional last-active extraction, count-leading-sign/zero helpers, equality/greater-or-equal/greater-than comparisons, and wide comparisons against 64-bit operands. The chunk ends inside the `svcmpgt_wide_u32` wrapper; its closing body and the remaining generated intrinsics are outside this range.

## APIs And Entry Points

- Every visible API is a `pub fn` intrinsic wrapper annotated with `#[inline]`, `#[target_feature(enable = "sve")]`, and `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]`.
- Test builds attach `#[cfg_attr(test, assert_instr(...))]` to check the expected emitted AArch64 SVE instruction mnemonic, such as `fabd`, `sabd`, `uabd`, `fabs`, `facge`, `fadd`, `add`, `fadda`, `faddv`, `adr`, `and`, `asr`, `asrd`, `bic`, `brka`, `fcadd`, `clasta`, `clastb`, `cls`, `clz`, `fcmla`, `fcmeq`, `cmpeq`, `fcmge`, `cmpge`, `cmphs`, `fcmgt`, `cmpgt`, and `cmphi`.
- The basic wrapper shape declares an `unsafe extern "unadjusted"` LLVM intrinsic with a target-specific `link_name`, then calls it in a small `unsafe` block.
- Public vector types include `svbool_t`, `svfloat32_t`, `svfloat64_t`, signed and unsigned integer vectors for 8/16/32/64-bit lanes, and scalar immediates or scalar reduction results where the Arm intrinsic requires them.
- Many APIs provide ACLE-style variants:
  - `_m` wrappers take a predicate and use merge/inactive semantics directly exposed by LLVM or by an explicit inactive argument.
  - `_x` wrappers generally delegate to `_m` with the original input as inactive/merged value.
  - `_z` wrappers use `svsel_*` with `svdup_n_*` zero values to zero inactive lanes before delegating.
  - `_n_*` wrappers duplicate scalar operands with `svdup_n_*` before delegating to vector forms.
- Const-generic immediate APIs in this range include `svasrd_n_*::<IMM2>`, `svcadd_*::<IMM_ROTATION>`, `svcmla_*::<IMM_ROTATION>`, and `svcmla_lane_f32::<IMM_INDEX, IMM_ROTATION>`. They validate legal immediate ranges with `static_assert!` or `static_assert_range!`.

## Control Flow

There is no complex runtime control flow. Each generated wrapper follows one of a few straight-line patterns:

1. Direct LLVM intrinsic wrappers convert the public predicate to LLVM's lane-width-specific internal predicate (`svbool2_t`, `svbool4_t`, `svbool8_t`, or `svbool_t`) using `pg.sve_into()`, call the linked LLVM intrinsic, and return its vector or scalar result.
2. Unsigned wrappers sometimes call an LLVM signed-vector signature after bit reinterpretation through `AsSigned`/`AsUnsigned`, because LLVM intrinsic names/signatures operate on integer bit patterns while Rust exposes signed and unsigned newtypes separately.
3. Alias or convenience wrappers delegate to a more primitive wrapper. Examples include unsigned `svadd_u*` delegating through signed `svadd_s*`, less-than absolute comparisons reversing operands and calling greater-than variants, `_n` forms duplicating scalar operands, and `_x`/`_z` forms reusing `_m` forms.
4. Predicate-returning compare wrappers call LLVM intrinsics returning internal predicate vectors and convert back to public `svbool_t`.
5. Immediate wrappers first enforce compile-time value restrictions, then pass the const value to the LLVM intrinsic. Invalid immediates are intended to fail at compile time rather than silently lowering to invalid machine code.

The visible code never loops, allocates, mutates global state, or performs data-dependent branching beyond compile-time assertions embedded in const-generic wrappers.

## State And Data Flow

- The chunk is stateless: it declares no structs, enums, modules, static mutable data, or persistent local state.
- Data enters through SVE vector newtypes, predicates, scalar immediates, or scalar initial values for reductions. Results are returned directly as SVE vectors, predicates, or scalar reduction outputs.
- Predicate state is transformed only to satisfy LLVM ABI requirements. Public `svbool_t` values are narrowed/widened to internal predicate vector widths matching the element lane count, then converted back for comparison results.
- Inactive-lane behavior is encoded by wrapper composition:
  - `_m` forms preserve or merge inactive lanes according to the intrinsic form.
  - `_z` forms explicitly select zero into inactive lanes before invoking the core operation.
  - `_x` forms generally do not create a separate inactive value and are implemented as aliases to the merge form.
- Scalar `_n` operands become full SVE vectors through `svdup_n_f32`, `svdup_n_f64`, `svdup_n_s*`, or `svdup_n_u*`. Those helpers are defined elsewhere in `generated.rs`, so this chunk depends on later or prior generated definitions depending on textual order and Rust item resolution.
- Reduction functions such as `svadda_*`, `svaddv_*`, and `svandv_*` collapse active lanes under a predicate and return Rust scalar integers or floats.
- Address-generation wrappers reinterpret unsigned bases as signed vectors for LLVM calls, then reinterpret the result back to unsigned vector types.

## Dependencies

- `super::*` supplies the SVE vector types, internal predicate types, conversion traits (`SveInto`, `AsSigned`, `AsUnsigned`), tuple/vector support, `static_assert!`, `static_assert_range!`, and helper intrinsics such as `svdup_n_*` and `svsel_*` that many wrappers use.
- `crate::core_arch::arch::aarch64::*` supplies AArch64 architecture support used by this generated module.
- LLVM AArch64 SVE intrinsic symbols are referenced through `#[cfg_attr(target_arch = "aarch64", link_name = "...")]`, for example `llvm.aarch64.sve.fabd.nxv4f32`, `llvm.aarch64.sve.add.nxv16i8`, `llvm.aarch64.sve.asrd.nxv2i64`, and `llvm.aarch64.sve.fcmla.nxv4f32`.
- Rust target-feature gating is central: all wrappers require `#[target_feature(enable = "sve")]`, and callers must uphold normal target-feature safety rules when invoking these APIs.
- Tests depend on `stdarch_test::assert_instr` under `#[cfg(test)]` to verify lowering against expected instruction mnemonics and immediate encodings.
- Arm ACLE documentation URLs in doc attributes define the intended public semantic contract for each intrinsic name.

## Risks And Invariants

- This file is generated and explicitly says not to modify it directly. Behavioral fixes should be made in `crates/stdarch-gen-arm/spec/` and regenerated, or manual changes may be overwritten.
- ABI fidelity is the main invariant. Each extern signature must match LLVM's exact scalable-vector type shape, predicate lane width, scalar immediate type, return type, and link name. A mismatch can miscompile or fail during LLVM lowering.
- Predicate conversion is easy to get wrong. Float32/int32 operations require `svbool4_t`, float64/int64 operations require `svbool2_t`, 16-bit operations require `svbool8_t`, and 8-bit operations often use the public 16-lane `svbool_t` directly.
- Unsigned operations often reinterpret through signed vector types to call LLVM. These conversions must remain bit-preserving; replacing them with numeric casts would change semantics.
- `_z`, `_m`, `_x`, and `_n` wrapper relationships encode Arm inactive-lane semantics. A seemingly simple delegation change can alter inactive lanes while preserving active-lane instruction names.
- Immediate wrappers rely on const assertions for valid encodings: `svasrd_n_s8/s16/s32/s64` require shifts in `1..=lane_bits`, `svcadd` allows rotations 90 or 270, `svcmla` allows 0/90/180/270, and `svcmla_lane_f32` also restricts lane index to `0..=1`.
- Some comparison aliases implement less-than/less-or-equal by swapping operands and using greater-than/greater-or-equal intrinsics. That is intentional but must preserve floating-point compare semantics, including NaN behavior as defined by the underlying SVE compare.
- Because all wrappers are unstable public APIs, generated names, signatures, docs, and feature attributes are part of the exposed `stdarch_aarch64_sve` surface even though the feature has not stabilized.

## Unresolved Cross-Chunk References

- The chunk ends in the middle of `svcmpgt_wide_u32`; its unsafe extern block, call, closing brace, scalar `_n` wrapper, and subsequent compare-less-than and later intrinsic families are in the next chunk.
- Helper definitions used heavily here, including `svdup_n_*`, `svsel_*`, conversion trait implementations, internal predicate type definitions, and const assertion macros, are outside this source slice or in `sve/mod.rs`.
- The generator specification under `crates/stdarch-gen-arm/spec/` is not visible here, so this report can describe emitted patterns but not the source data that produced them.
- Architecture-level safety requirements for calling `#[target_feature(enable = "sve")]` functions and any higher-level public re-export behavior are managed by surrounding `core_arch` modules outside this range.
- Later chunks may define additional overload families, tuple/lane forms, load/store intrinsics, and helper functions that complete the ACLE coverage and resolve forward references made by wrappers in this opening chunk.
