## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_mulx.c`
- Purpose: CodeGen regression test for ACLE `svmulx*` floating-point multiply-extended intrinsics on AArch64 SVE, including vector-vector and vector-scalar forms.
- Important symbols/config: `MODE_ATTR` adds `__arm_streaming` under SME; `SVE_ACLE_FUNC` switches between overloaded and non-overloaded ACLE spellings; `RUN` lines cover C/C++, normal/overloaded forms, IR checking, and assembly-only acceptance under both `+sve` and `+sme`.
- Dependencies: `<arm_sve.h>` types and builtins; LLVM IR intrinsics such as `llvm.aarch64.sve.fmulx.*`, `llvm.aarch64.sve.fmulx.u.*`, and `llvm.aarch64.sve.convert.from.svbool.*`; `opt` and `FileCheck`.
- Integration role: Verifies Clang lowers `_z`, `_m`, `_x` and `_n_` variants for `f16/f32/f64` correctly, including predicate narrowing from `svbool_t` to lane-size masks and scalar splatting for `_n_` forms.
- Risks: The `_x` forms intentionally check `.u` intrinsics and leave inactive lanes unspecified, so backend lowering changes can break checks even if semantics stay valid; `_z` forms rely on explicit zeroing via `select`; scalar broadcast patterns (`insertelement` + `shufflevector`) are brittle against IR canonicalization.
- Study notes: This file is a good map of SVE predication modes: `_z` zeroes inactive lanes before `fmulx`, `_m` merges with the first operand, `_x` uses unspecified inactive lanes, and `_n_` variants expose how scalar ACLE arguments become vector splats in IR.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_nand.c`
- Purpose: Minimal regression test for boolean `svnand_b_z`.
- Important symbols/config: Same shared `MODE_ATTR`, `SVE_ACLE_FUNC`, and multi-mode `RUN` matrix as other files.
- Dependencies: `<arm_sve.h>` and `llvm.aarch64.sve.nand.z.nxv16i1`.
- Integration role: Confirms `svbool_t` NAND uses the dedicated predicate intrinsic directly, without mask-width conversion or auxiliary lowering.
- Risks: Coverage is intentionally narrow: only `_b_z` is tested, so merge/undef-style variants or non-boolean overload issues would not be caught here.
- Study notes: Unlike element-typed data intrinsics, predicate-only ops stay in `<vscale x 16 x i1>` form and avoid `convert.from.svbool`.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_neg.c`
- Purpose: Regression test for integer and floating `svneg*` predicated negation across signed integer and floating element widths.
- Important symbols/config: Functions cover `_z`, `_m`, `_x` for `s8/s16/s32/s64` and `f16/f32/f64`; integer lowering uses `llvm.aarch64.sve.neg.*`, floating lowering uses `llvm.aarch64.sve.fneg.*`.
- Dependencies: `<arm_sve.h>`, mask conversions for widths narrower than `svbool_t`, and FileCheck patterns for inactive-lane seed values (`zeroinitializer`, explicit `inactive`, or `undef`).
- Integration role: Checks Clang picks the correct intrinsic family by element type and threads the correct inactive operand for each predication mode.
- Risks: The file encodes exact IR seed operands, so innocuous lowering refactors can fail the test; it does not exercise unsigned integer negation or scalar forms.
- Study notes: This is a clean reference for how Clang represents inactive-lane policy in predicated unary ops: `_z` passes zero, `_m` passes caller-supplied inactive data, `_x` passes `undef`.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_nmad.c`
- Purpose: Tests `svnmad*` floating negative multiply-add ACLE intrinsics, both vector and scalar-last-operand forms.
- Important symbols/config: Covers `f16/f32/f64`, predication modes `_z/_m/_x`, and `_n_` scalar forms; `_z` uses `select` to zero inactive lanes before fused op; `_x` checks lowering to `llvm.aarch64.sve.fnmla.u.*` with operand reordering instead of direct `fnmad`.
- Dependencies: `<arm_sve.h>`, `llvm.aarch64.sve.fnmad.*`, `llvm.aarch64.sve.fnmla.u.*`, `convert.from.svbool`, and scalar splat IR.
- Integration role: Verifies Clang’s semantic normalization for negative fused multiply-add, especially the alternate intrinsic chosen for `_x` forms and the scalar broadcast path.
- Risks: Operand order is semantically significant here; the `_x` checks are especially fragile because they validate a transformed equivalent form rather than a same-name intrinsic. Scalar splat IR may also change under optimization.
- Study notes: This file shows that ACLE names do not always map 1:1 to LLVM intrinsic names; `_x` can be lowered through a different fused intrinsic with swapped arguments.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_nmla.c`
- Purpose: Regression test for `svnmla*` negative multiply-accumulate intrinsics.
- Important symbols/config: Same structure as `nmad`: `f16/f32/f64`, `_z/_m/_x`, plus `_n_` scalar variants; checks `llvm.aarch64.sve.fnmla.*` and `fnmla.u.*`.
- Dependencies: `<arm_sve.h>`, predicate conversion intrinsics, scalar broadcast IR for `_n_`, and FileCheck.
- Integration role: Confirms the direct lowering path for `svnmla` and the correct inactive-lane handling for each predication mode.
- Risks: Because `svnmla` and related fused ops differ only by sign/accumulate convention, a subtle operand/sign bug could pass casual review; this file only validates the exact expected IR for the covered overloads.
- Study notes: Compare with `acle_sve_nmad.c`: `svnmla` generally lowers directly to `fnmla`, whereas `svnmad` sometimes lowers through a reordered equivalent.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_nmls.c`
- Purpose: Regression test for `svnmls*` negative multiply-subtract intrinsics.
- Important symbols/config: Covers `f16/f32/f64`, `_z/_m/_x`, and `_n_` scalar forms; checks `llvm.aarch64.sve.fnmls.*` and `fnmls.u.*`.
- Dependencies: `<arm_sve.h>`, SVE predicate conversion, scalar splat construction, `opt`, and FileCheck.
- Integration role: Ensures Clang preserves the subtract form and predication semantics while lowering both vector and vector-scalar ACLE entry points.
- Risks: The distinction from `nmla`/`nmsb` is mainly sign and accumulation order, making this a likely area for swapped-operand regressions; only floating types are covered.
- Study notes: The `_z` path again demonstrates explicit zeroing before the fused intrinsic, which is a recurring pattern for predicated arithmetic tests in this directory.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_nmsb.c`
- Purpose: Regression test for `svnmsb*` negative multiply-subtract-by form across vector and scalar-last-operand overloads.
- Important symbols/config: Covers `f16/f32/f64`, `_z/_m/_x`, and `_n_`; `_z/_m` check `llvm.aarch64.sve.fnmsb.*`, while `_x` checks lowering through `llvm.aarch64.sve.fnmls.u.*` with reordered operands.
- Dependencies: `<arm_sve.h>`, predicate conversion intrinsics, scalar splat IR, and FileCheck-generated expectations.
- Integration role: Validates another nontrivial fused-op lowering where the ACLE name may map to a different LLVM intrinsic under `_x` semantics.
- Risks: High susceptibility to operand-order mistakes and semantic confusion between `nmsb`, `nmls`, `nmad`, and `nmla`; `_x` checks hard-code one canonical lowering choice.
- Study notes: Together with `nmad`, this file is useful for studying how Clang encodes mathematically equivalent fused operations by changing intrinsic family plus argument order.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_nor.c`
- Purpose: Minimal boolean regression test for `svnor_b_z`.
- Important symbols/config: Same common macro/test harness pattern; single checked function.
- Dependencies: `<arm_sve.h>` and `llvm.aarch64.sve.nor.z.nxv16i1`.
- Integration role: Confirms direct lowering of predicate NOR to the dedicated LLVM intrinsic.
- Risks: Very narrow surface area; does not cover typed vector forms or alternative predication modes.
- Study notes: Like `nand`, this file is an example of predicate-only operations bypassing lane-width mask conversion.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_not.c`
- Purpose: Broad regression test for bitwise `svnot*` over signed, unsigned, and predicate types.
- Important symbols/config: Covers `_z/_m/_x` for `s8/s16/s32/s64` and `u8/u16/u32/u64`, plus boolean `svnot_b_z`; integer forms lower to `llvm.aarch64.sve.not.*`; boolean form lowers to `llvm.aarch64.sve.eor.z.nxv16i1` with `pg` as the inversion mask.
- Dependencies: `<arm_sve.h>`, mask conversion intrinsics for narrower lanes, and FileCheck expectations for inactive seeds.
- Integration role: Verifies Clang treats integer `not` as a predicated data op and boolean `not` as predicate XOR-with-mask, which is ABI/tooling relevant because `svbool_t` is represented differently from data vectors.
- Risks: The boolean lowering is non-obvious and could change if a dedicated predicate-not intrinsic is introduced; duplicated signed/unsigned coverage mostly checks the same IR shape and may miss type-system-only issues.
- Study notes: This file is a strong example of type-driven lowering divergence: same ACLE concept, but predicate inversion uses predicate algebra while integer inversion uses element-wise data intrinsics.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_orn.c`
- Purpose: Minimal regression test for boolean `svorn_b_z`.
- Important symbols/config: Reuses the standard `MODE_ATTR`, `SVE_ACLE_FUNC`, and multi-mode `RUN` setup; single function under test.
- Dependencies: `<arm_sve.h>` and `llvm.aarch64.sve.orn.z.nxv16i1`.
- Integration role: Checks direct predicate OR-with-NOT lowering for `svbool_t`.
- Risks: Like `nand`/`nor`, test breadth is minimal and limited to boolean zeroing form.
- Study notes: The small boolean files (`nand`, `nor`, `orn`) collectively document that predicate logic intrinsics typically lower straight to dedicated `nxv16i1` LLVM ops with no extra IR scaffolding.
