# Chunk Research: chunk_77c68dc48003_0007

Source: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve/generated.rs`
Line range: 29515-35073

## Scope

This chunk is a generated section of AArch64 SVE intrinsic wrappers. It starts on the test-instruction attribute for `svnmad_f64_z`, covers floating negated multiply-add/subtract wrappers, predicate and bitwise helpers, prefetch wrappers, predicate tests and constructors, saturating arithmetic and vector-length-count increment/decrement helpers, reciprocal estimate helpers, and the beginning of the large `svreinterpret_*_*` family. The final line is inside `svreinterpret_u32_s16`, so the following reinterpret wrappers continue in the next chunk.

Every public wrapper is annotated with `#[inline]`, `#[target_feature(enable = "sve")]`, and `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]`. Most wrappers also carry generated Arm documentation links and, under tests, `assert_instr(...)` expectations tying the Rust wrapper to the desired SVE instruction mnemonic.

## APIs

Visible public API families:

- Floating negated fused operations: `svnmad_f64_z` and `svnmad_n_f64_z`, then complete `svnmla_*`/`svnmls_*`/`svnmsb_*` groups for `f32` and `f64`, with `_m`, `_x`, `_z`, and scalar `_n_*` variants where applicable.
- Predicate/bitwise helpers: `svnor_b_z`, `svnot_b_z`, `svnot_{s,u}{8,16,32,64}_{m,x,z}`, `svorn_b_z`, `svorr_b_z`, `svorr_{s,u}{8,16,32,64}_{m,x,z}`, and scalar-operand `svorr_n_*` variants.
- OR reductions: `svorv_{s,u}{8,16,32,64}` returning scalar integer values.
- Predicate generation and traversal: `svpfalse_b`, `svpfirst_b`, `svpnext_b{8,16,32,64}`, `svptest_{any,first,last}`, `svptrue_b{8,16,32,64}`, and `svptrue_pat_b{8,16,32,64}`.
- Prefetch APIs: unsafe `svprf{b,h,w,d}` base-pointer prefetches, gather prefetches with signed/unsigned 32-bit and 64-bit offsets or indexes, base-vector gather forms, base-vector plus scalar offset/index forms, and `svprf{b,h,w,d}_vnum` helpers.
- Saturating arithmetic: `svqadd_{s,u}{8,16,32,64}`, scalar `svqadd_n_*`, `svqsub_{s,u}{8,16,32,64}`, and scalar `svqsub_n_*`.
- Saturating vector-length count helpers: `svqdec*` and `svqinc*` scalar forms for `b/h/w/d` element sizes over `i32`, `i64`, `u32`, and `u64`; pattern forms with `PATTERN: svpattern`; vector forms such as `svqdech_s16`, `svqdecw_s32`, `svqdecd_s64`, and unsigned equivalents; predicate-count forms `svqdecp_*` and `svqincp_*`.
- Bit reversal and reciprocal estimates: `svrbit_{s,u}{8,16,32,64}_{m,x,z}`, `svrdffr`, `svrdffr_z`, `svrecpe_{f32,f64}`, `svrecps_{f32,f64}`, and `svrecpx_{f32,f64}_{m,x,z}`.
- Reinterpretation wrappers from line 34408 onward: visible target families include `svreinterpret_f32_*`, `svreinterpret_f64_*`, `svreinterpret_s8_*`, `svreinterpret_s16_*`, `svreinterpret_s32_*`, `svreinterpret_s64_*`, `svreinterpret_u8_*`, `svreinterpret_u16_*`, and the first four `svreinterpret_u32_*` variants through `svreinterpret_u32_s16`.

Most APIs are safe public functions because they model CPU operations on SVE vector/predicate values. The prefetch families are explicitly `pub unsafe fn` because their docs require pointer-offset safety for each active lane, and base-vector gather forms additionally warn that lane addresses lack pointer provenance.

## Control Flow

The local control flow is deliberately shallow and generated:

1. Direct intrinsic wrappers declare an `unsafe extern "unadjusted"` block for one LLVM AArch64 SVE intrinsic, convert generic `svbool_t` predicates to lane-width-specific predicate types with `.sve_into()` where needed, call the LLVM intrinsic, then convert the result back if needed.
2. `_n_*` scalar variants duplicate the scalar operand with `svdup_n_*` and delegate to the vector form.
3. `_x` variants generally delegate to `_m` forms, preserving inactive lanes according to the underlying operation semantics.
4. `_z` variants synthesize zeroing by selecting the active source with `svsel_*` against a zero vector, then call the `_m` form. For unary operations such as `svnot_*_z`, the zero value is passed as the inactive result.
5. Unsigned integer wrappers frequently reuse signed LLVM intrinsic forms by calling `.as_signed()` on inputs and `.as_unsigned()` on results.
6. Prefetch wrappers either call LLVM prefetch intrinsics directly or adapt arguments: unsigned 32-bit gather values are passed through `.as_signed()`, base-vector forms pass a zero scalar index, and `_index` forms scale the scalar index with `unchecked_shl(1)`, `unchecked_shl(2)`, or `unchecked_shl(3)` for halfword, word, or doubleword units.
7. `svprf*_vnum` helpers compute a vector-length-relative address with `base.offset(svcnt{b,h,w,d}() as isize * vnum as isize)` and delegate to the corresponding base prefetch wrapper.
8. Const-generic `svqdec*` and `svqinc*` forms use `static_assert_range!(IMM_FACTOR, 1..=16)` before calling LLVM intrinsics or delegating to pattern forms.
9. Reinterpretation wrappers are all single-expression transmute wrappers over `crate::intrinsics::transmute_unchecked`.

There is no branching, looping, allocation, I/O, or mutable global state in this chunk.

## State And Data

No local state is stored. The only state-like inputs are SVE vector and predicate values supplied by callers, const-generic operands such as `OP: svprfop`, `PATTERN: svpattern`, and `IMM_FACTOR`, and raw pointers or address-vector inputs for the unsafe prefetch APIs.

The generated wrappers depend on SVE's scalable vector ABI. Predicate widths are represented with types such as `svbool_t`, `svbool2_t`, `svbool4_t`, `svbool8_t`, and `svbool16_t`; numeric vectors use `svint*_t`, `svuint*_t`, and `svfloat*_t`. The wrappers preserve inactive-lane semantics through the suffix convention used across the file: `_m` for merge/inactive operand, `_x` for don't-care inactive lanes as implemented by delegation, and `_z` for zeroing.

## Dependencies

Important dependencies visible from this chunk:

- LLVM AArch64 SVE intrinsic symbols named in `link_name`, including `llvm.aarch64.sve.fnmla`, `fnmls`, `fnmsb`, `nor.z`, `not`, `orn.z`, `orr`, `orv`, `pfirst`, `pnext`, `prf`, gather prefetch families, `ptest`, `ptrue`, `sqadd`, `uqadd`, `sqdec*`, `uqdec*`, `sqinc*`, `uqinc*`, `sqsub`, `uqsub`, `rbit`, `rdffr.z`, `frecpe`, `frecps`, and `frecpx`.
- Wrapper types and conversion traits/methods defined elsewhere in the SVE module: `svbool_t`, lane-specific predicate aliases, `svint*_t`, `svuint*_t`, `svfloat*_t`, `.sve_into()`, `.as_signed()`, and `.as_unsigned()`.
- Helper intrinsics and macros defined outside this chunk: `svdup_n_*`, `svsel_*`, `svcnt{b,h,w,d}`, `static_assert_range!`, and `crate::intrinsics::transmute_unchecked`.
- Public enum/const-generic types `svpattern` and `svprfop`.
- Test-only infrastructure for `#[cfg_attr(test, assert_instr(...))]`.
- Rust target feature gating for `sve`; callers must compile for AArch64 SVE or use target-feature-aware dispatch.

## Risks

- LLVM link names are part of the wrapper's ABI contract with rustc/LLVM. Typographical mistakes are easy in generated code and can silently route a wrapper to the wrong intrinsic shape; this chunk even contains `nvx16i1` spelling in the `svorn_b_z`/`svorr_b_z` link names, which should be verified against the generator or existing build coverage.
- Predicate conversion width must match the vector element size. A wrong `svbool{2,4,8,16}_t` conversion would miscompile active-lane behavior even though Rust types still line up at the wrapper boundary.
- `_z` wrappers depend on `svsel_*` and `svdup_n_*` matching the documented zeroing semantics. This is especially important for fused floating operations where argument order is semantically meaningful.
- Unsafe prefetch wrappers expose pointer arithmetic obligations to callers. The `_vnum` helpers call `pointer::offset` after scaling by runtime vector length; overflow or out-of-object addressing would violate the documented safety preconditions.
- Base-vector gather prefetches explicitly use integer-like addresses without provenance. They are unsafe and semantically closer to exposed-address pointer reconstruction than ordinary Rust references.
- Scalar index forms use `unchecked_shl` for element-size scaling. The shift counts are fixed and small, but the resulting `i64` may still overflow before reaching the intrinsic if callers supply large indexes; safety and architecture semantics are not enforced locally.
- `static_assert_range!(IMM_FACTOR, 1..=16)` is critical for immediate operands accepted by SVE count instructions. If the macro behavior changes or a wrapper misses the assertion, invalid immediates could reach codegen.
- Reinterpret wrappers rely on `transmute_unchecked` between scalable vector types. Correctness depends on all participating SVE vector types having compatible scalable layouts and on the generator keeping source and destination type names aligned.
- This is generated unstable API surface. Manual edits would be fragile because many wrappers follow repeated naming, documentation, `assert_instr`, predicate-width, and LLVM-name conventions.

## Unresolved Cross-Chunk References

- The chunk starts at line 29515 on an attribute for `svnmad_f64_z`; the documentation and preceding `svnmad_*` variants begin before this range.
- `svnmad_f64_z` delegates to `svnmad_f64_m`, which is defined before this chunk.
- Many helper wrappers used here, including `svdup_n_*`, `svsel_*`, `svcnt*`, conversion helpers, type aliases, and `static_assert_range!`, are defined outside this chunk.
- The reinterpret family continues after line 35073 with `svreinterpret_u32_s32`, `svreinterpret_u32_s64`, and later unsigned target/source combinations.
- The source file is generated; the generator/templates that produce these wrappers are outside this chunk and are needed to assess whether repeated spelling patterns, safety docs, and `assert_instr` annotations are authoritative.
