## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_sub.c`
- Purpose: exhaustive CodeGen coverage for `svsub*` ACLE intrinsics across integer and floating-point types, scalar-immediate `_n_` forms, and predicate policies `_z`, `_m`, `_x`.
- Important symbols/config: `MODE_ATTR` adds `__arm_streaming` under SME; `SVE_ACLE_FUNC` switches between full and overloaded spellings; `RUN` lines exercise C/C++, normal/overloaded forms, SVE codegen, and basic assembly acceptance under SVE/SME.
- Dependencies: `arm_sve.h`; LLVM AArch64 SVE intrinsics such as `llvm.aarch64.sve.sub*`, `fsub*`, `sub.u*`, and `convert.from.svbool.*`; `FileCheck` patterns depend on `opt -passes=mem2reg,tailcallelim`.
- Integration role: verifies Clang lowers ACLE subtraction APIs to the expected LLVM IR shape, including predicate narrowing for non-8-bit lanes, zeroing via `select` for `_z`, passthrough for `_m`, and “don’t-care/unchecked” lowering via `.u` intrinsics for `_x`.
- Risks: highly brittle to IR spelling or lowering strategy changes; the generated checks lock in exact intrinsic choice and operand order. `_x` forms intentionally rely on undefined inactive lanes, so the test is about lowering contract, not semantic safety.
- Study notes: scalar forms broadcast with `insertelement` + `shufflevector`; 8-bit predicates use raw `svbool_t`, wider lanes require `convert.from.svbool`; floating-point subtraction maps to `fsub`/`fsub.u`, while integer uses `sub`/`sub.u`.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_subr.c`
- Purpose: mirrors `acle_sve_sub.c` but for reverse subtraction `svsubr*`, validating operand reversal in lowered IR.
- Important symbols/config: same `MODE_ATTR` and `SVE_ACLE_FUNC` scaffolding; same SVE/SME and overloaded-form `RUN` matrix.
- Dependencies: `arm_sve.h`; LLVM intrinsics `llvm.aarch64.sve.subr*`, `fsubr*`, plus `.u` variants used for `_x` forms and standard `convert.from.svbool.*` helpers.
- Integration role: confirms Clang preserves reverse-subtract semantics in all ACLE entrypoints, including vector-vector and vector-scalar-broadcast forms, rather than reusing plain subtract with wrong operand order.
- Risks: operand-order regressions are the main failure mode; `_x` checks are especially sensitive because they verify reversal by expecting `sub.u(... op2, op1)` or scalar-splat first. Lane-inactive semantics are still not runtime-tested here.
- Study notes: `_z` forms still zero inactive lanes before the operation; `_m` keeps passthrough semantics; `_x` lowers to unordered `.u` intrinsics with reversed operands. Scalar `_n_` tests are useful for spotting exactly where broadcast happens relative to operand reversal.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_sudot.c`
- Purpose: tests `svsudot*` mixed-sign dot-product intrinsics requiring SVE plus `+i8mm`.
- Important symbols/config: `RUN` lines add `-target-feature +i8mm`; functions cover plain, scalar-broadcast (`_n_`), and lane-indexed `svsudot_lane_*` forms; `MODE_ATTR` again enables SME streaming decoration when applicable.
- Dependencies: `arm_sve.h`; LLVM intrinsics `llvm.aarch64.sve.usdot.nxv4i32` and `llvm.aarch64.sve.sudot.lane.nxv4i32`.
- Integration role: validates ACLE front-end selection for i8 matrix-multiply-related dot products and checks immediate lane arguments are embedded directly in IR.
- Risks: lane coverage is only for immediates `0..3`, so this file locks in accepted encodings but does not probe out-of-range diagnostics. As with similar tests, checks are brittle to intrinsic renaming or operand canonicalization.
- Study notes: plain `svsudot_s32` lowers to `usdot` with signed/unsigned lane interpretation encoded by intrinsic choice; `_n_` form broadcasts a scalar unsigned byte with `insertelement` + `shufflevector`; lane forms encode the lane as an `i32` immediate.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_tbl.c`
- Purpose: CodeGen coverage for `svtbl*` table-lookup intrinsics across integer, floating, and bfloat16 element types.
- Important symbols/config: standard overloaded/non-overloaded macro setup plus SME-aware `MODE_ATTR`; tests one function per supported element type and one deliberate `bf16` warning case.
- Dependencies: `arm_sve.h`; LLVM intrinsics `llvm.aarch64.sve.tbl.*`; `svtbl_bf16` is intentionally missing enough that the source expects `implicit declaration` while still checking emitted IR.
- Integration role: checks Clang maps table lookup to typed `tbl` intrinsics and uses unsigned index vector element widths matching the data element width.
- Risks: the `bf16` case is unusual because it couples warning behavior with IR expectations; that can be fragile if header support changes. No predicate or bounds semantics are exercised, only direct lowering.
- Study notes: integer and float versions differ only by intrinsic element type; indices are always unsigned vectors of the same lane width as the table data. The `bf16` test is a useful signal that this file also tracks header/API exposure, not just backend lowering.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_tmad.c`
- Purpose: tests floating-point `svtmad` lowering for f16/f32/f64 with immediate control values.
- Important symbols/config: only `SVE_ACLE_FUNC` is present; no SME attribute here. Functions use constant immediate `0`, with an extra f16 case using immediate `7`.
- Dependencies: `arm_sve.h`; LLVM intrinsics `llvm.aarch64.sve.ftmad.x.*`.
- Integration role: verifies Clang emits the `.x` form of `ftmad` and passes the immediate operand through as a constant integer in IR.
- Risks: immediate-space coverage is minimal; only one nonzero value is checked, and only for f16. The file validates encoding/lowering, not numerical semantics.
- Study notes: all forms are unpredicated and return directly from the intrinsic call. The extra `test_svtmad_f16_1` exists mainly to prove nonzero immediates survive lowering.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_trn1-fp64.c`
- Purpose: tests the `q`-suffixed transpose-first-half intrinsics (`svtrn1q`) enabled by `+f64mm`, across scalar-like lane types and bf16.
- Important symbols/config: `RUN` lines require `-target-feature +f64mm`; uses the overloaded-form macro but no SME attribute. Functions invoke `svtrn1q_*`, not plain `svtrn1_*`.
- Dependencies: `arm_sve.h`; LLVM intrinsics `llvm.aarch64.sve.trn1q.*`.
- Integration role: distinguishes the `q` ACLE surface from regular `trn1`, ensuring Clang selects the `trn1q` intrinsic family under the feature gate.
- Risks: because the file only checks positive lowering, it does not document diagnostics when `+f64mm` is absent. The naming overlap with plain `trn1` makes this a regression-sensitive area.
- Study notes: despite the filename, coverage spans integer, float, unsigned, and bf16 types; the “fp64” part is really about the feature gate and `q` variant availability.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_trn1.c`
- Purpose: baseline CodeGen coverage for standard `svtrn1` intrinsics over integer, float, predicate, and bf16 types.
- Important symbols/config: full SVE/SME `RUN` matrix; `MODE_ATTR` is present; bool forms use direct calls like `svtrn1_b8` rather than the macro.
- Dependencies: `arm_sve.h`; LLVM intrinsics `llvm.aarch64.sve.trn1.*`, specialized predicate forms `trn1.b16/.b32/.b64`, and `nxv16i1` for `b8`.
- Integration role: confirms Clang selects the correct `trn1` intrinsic variant per element width, including the distinct lowering path for `svbool_t`.
- Risks: predicate lowering is easy to regress because `b8` uses an `nxv16i1` intrinsic while wider boolean element views use named `b16/b32/b64` forms. Checks are exact and will break on canonicalization changes.
- Study notes: compare this file with `trn1-fp64.c` to see the split between plain and `q` APIs. The bool cases show that ACLE boolean element-width aliases do not all lower identically.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_trn2-fp64.c`
- Purpose: companion to `trn1-fp64.c`, validating `svtrn2q` lowering under `+f64mm`.
- Important symbols/config: same `+f64mm` gating and overloaded/non-overloaded coverage; functions call `svtrn2q_*`.
- Dependencies: `arm_sve.h`; LLVM intrinsics `llvm.aarch64.sve.trn2q.*`.
- Integration role: ensures Clang maps second-half transpose `q` intrinsics to the right LLVM entrypoints for each supported type.
- Risks: like the `trn1q` file, this only proves success cases with the feature present. The overlap between plain `trn2` and `trn2q` APIs makes the test important for feature-conditioned builtin selection.
- Study notes: structure is intentionally parallel to `trn1-fp64.c`; the main thing to watch is intrinsic family name `trn2q` rather than operand typing.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_trn2.c`
- Purpose: baseline `svtrn2` CodeGen tests for integer, float, predicate, and bf16 types.
- Important symbols/config: same macro and SME-aware setup as `trn1.c`; bool forms again bypass the macro and use explicit `svtrn2_b*` names.
- Dependencies: `arm_sve.h`; LLVM intrinsics `llvm.aarch64.sve.trn2.*`, predicate-specific `trn2.b16/.b32/.b64`, and `nxv16i1` for `b8`.
- Integration role: checks the second-half transpose APIs lower distinctly from `trn1` while preserving the same per-type selection rules.
- Risks: the predicate cases are again the sharp edge because the intrinsic family differs by boolean granularity. This file verifies exact IR shape only, not vector permutation semantics at execution time.
- Study notes: best read side-by-side with `trn1.c`; differences are almost entirely in the intrinsic name (`trn2`) and expected permutation half.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_tsmul.c`
- Purpose: tests floating-point “times signed magnitude?” style `svtsmul` ACLE lowering for f16/f32/f64 with integer companion vectors.
- Important symbols/config: minimal setup with `SVE_ACLE_FUNC`; no SME-specific path; one function per FP width.
- Dependencies: `arm_sve.h`; LLVM intrinsics `llvm.aarch64.sve.ftsmul.x.*`.
- Integration role: ensures Clang chooses the typed `.x` `ftsmul` intrinsics and preserves the integer-vector second operand width.
- Risks: very narrow coverage; no predicates, immediates, or diagnostics. If semantics depend on special FP edge cases, this file will not catch them.
- Study notes: the signature pattern is FP vector + unsigned integer vector of matching lane width, returning FP vector; the IR names encode FP width while the integer operand type stays visible in the function signature.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_tssel.c`
- Purpose: analogous to `tsmul.c`, but for `svtssel` floating-point selection/transformation intrinsics.
- Important symbols/config: same lightweight macro setup, same per-width trio of tests, same absence of SME handling.
- Dependencies: `arm_sve.h`; LLVM intrinsics `llvm.aarch64.sve.ftssel.x.*`.
- Integration role: validates front-end binding from `svtssel_*` ACLE names to the corresponding typed LLVM intrinsics with integer-vector secondary operands.
- Risks: coverage is again thin and purely structural; only direct lowering is checked. Any future API expansion or predicate forms would need separate tests.
- Study notes: this file pairs naturally with `tsmul.c`; together they show a small family of unpredicated FP-vector intrinsics that differ mainly by intrinsic stem (`ftssel` vs `ftsmul`).
