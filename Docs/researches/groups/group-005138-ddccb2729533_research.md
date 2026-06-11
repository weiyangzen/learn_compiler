## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_orr.c`
- Purpose: exhaustive CodeGen coverage for SVE `svorr` across signed/unsigned vectors, merge modes `_z`/`_m`/`_x`, scalar-immediate `_n_*` forms, and boolean `svorr_b`.
- Important symbols/config: `MODE_ATTR` adds `__arm_streaming` under SME; `SVE_ACLE_FUNC` switches between full-name and overloaded ACLE spellings; checks distinguish `llvm.aarch64.sve.orr`, `llvm.aarch64.sve.orr.u`, and `llvm.aarch64.sve.orr.z`.
- Dependencies/integration: relies on `<arm_sve.h>`, Clang’s SVE builtin lowering, `opt` cleanup passes, and FileCheck; narrower element widths require `convert.from.svbool.*`; `_z` forms explicitly zero inactive lanes via `select`; scalar forms are splatted with `insertelement` + `shufflevector`.
- Risks/study notes: this file is mostly oracle data for frontend lowering, so drift usually means intrinsic-selection or predicate-lowering regressions; signed and unsigned cases intentionally share many IR shapes, so semantic differences live in ACLE typing and selected intrinsic variant.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_orv.c`
- Purpose: tests reduction OR intrinsics `svorv_*` for signed and unsigned element widths.
- Important symbols/config: same `MODE_ATTR`/`SVE_ACLE_FUNC` harness; expected IR uses `llvm.aarch64.sve.orv.nxv*` returning a scalar integer.
- Dependencies/integration: `svbool_t` is converted to width-specific predicate vectors for 16/32/64-bit lanes before the reduction call; 8-bit uses the full `<vscale x 16 x i1>` mask directly.
- Risks/study notes: good reference for how scalar reductions differ from per-lane ops; failures here likely indicate predicate-width conversion or reduction intrinsic naming issues rather than arithmetic bugs.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_pfalse.c`
- Purpose: verifies `svpfalse_b()` lowers to an all-false predicate constant.
- Important symbols/config: standard SME streaming attribute and overloaded-name macro setup, though only one ACLE entrypoint is exercised.
- Dependencies/integration: no backend intrinsic is expected; the check asserts a direct `zeroinitializer` return for `svbool_t`.
- Risks/study notes: this is a minimal constant-folding test; if it regresses, the frontend may start emitting unnecessary intrinsic calls for trivial predicate constructors.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_pfirst.c`
- Purpose: checks lowering of `svpfirst_b`, which computes the first active element in a predicate under another predicate.
- Important symbols/config: uses `SVE_ACLE_FUNC` to cover overloaded and non-overloaded forms; expected intrinsic is `llvm.aarch64.sve.pfirst.nxv16i1`.
- Dependencies/integration: operates purely on `svbool_t`; no width conversion is needed because the ACLE form here is the generic boolean predicate form.
- Risks/study notes: useful as a baseline for predicate-manipulation intrinsics that return predicates rather than scalars; regressions would show up as wrong intrinsic selection, not arithmetic IR differences.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_pnext.c`
- Purpose: verifies `svpnext_b8/b16/b32/b64`, which advance to the next active predicate bit pattern for different logical element sizes.
- Important symbols/config: only `MODE_ATTR` is defined here; functions call the concrete ACLE names directly rather than via `SVE_ACLE_FUNC`.
- Dependencies/integration: `b16/b32/b64` forms convert `svbool_t` to narrower predicate vectors before calling `llvm.aarch64.sve.pnext.*`, then convert back with `convert.to.svbool.*`; `b8` stays in the full predicate shape.
- Risks/study notes: this file is a clean example of the “predicate-as-logical-lane-width” convention in Clang SVE lowering; bugs here often come from mismatched predicate packing/unpacking rather than the core intrinsic.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_prfb.c`
- Purpose: tests byte prefetch intrinsics `svprfb` for immediate policies, `vnum` addressing, and several gather forms.
- Important symbols/config: `SVE_ACLE_FUNC` covers overloaded gather spellings; policy enums are checked as literal `i32` immediates `0..13`; gather tests are excluded under `__ARM_FEATURE_SME`.
- Dependencies/integration: base prefetch uses `llvm.aarch64.sve.prf.nxv16i1.p0`; `vnum` computes a GEP in units of `<vscale x 16 x i8>`; gather variants lower to `prfb.gather.*` intrinsics with either vector bases or scalar base plus vector offsets.
- Risks/study notes: `test_svprfb_gather_u32base_offset` contains an unreachable second `return` after the first one, so the test is intentionally checking only the first lowering path; this file is a good map of how ACLE addressing modes pick different gather intrinsic families.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_prfd.c`
- Purpose: analogous to `prfb`, but for doubleword prefetch (`svprfd`) and corresponding gather/indexed forms.
- Important symbols/config: same macro harness and immediate-policy coverage; `vnum` addressing uses doubleword vector units, and some gather helpers use explicit index scaling.
- Dependencies/integration: base form converts `svbool_t` to `<vscale x 2 x i1>` and calls `llvm.aarch64.sve.prf.nxv2i1.p0`; `svprfd_vnum` GEPs by `<vscale x 2 x i64>`; `*_base_index` cases multiply the scalar index by 8 via `shl`.
- Risks/study notes: this file makes the element-size scaling rules visible in IR; if the shift amount or GEP element type changes, the frontend/backend contract for memory stride has changed.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_prfh.c`
- Purpose: checks halfword prefetch (`svprfh`) lowering for direct, `vnum`, and gather/index forms.
- Important symbols/config: standard harness; immediate policies still map to `i32 0..13`; gather tests remain disabled for SME.
- Dependencies/integration: predicate conversion targets `<vscale x 8 x i1>`; `svprfh_vnum` GEPs in `<vscale x 8 x i16>` units; `*_base_index` forms scale the scalar index by 2.
- Risks/study notes: compare with `prfb/prfw/prfd` to see the consistent pattern: same ACLE surface, same policy enum encoding, only predicate width and scale factor vary with element size.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_prfw.c`
- Purpose: checks word prefetch (`svprfw`) lowering, including immediate policies, `vnum`, and gather/index addressing.
- Important symbols/config: same `MODE_ATTR` and optional overloaded-name coverage as the other prefetch files.
- Dependencies/integration: mask conversion goes to `<vscale x 4 x i1>`; `svprfw_vnum` uses a `<vscale x 4 x i32>` GEP; `*_base_index` variants shift the scalar index by 2 before calling `prfw.gather.scalar.offset.*`.
- Risks/study notes: this file, together with `prfb/prfh/prfd`, is a compact study set for understanding how Clang encodes SVE memory element size into IR type, predicate width, and scaled offset math.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ptest.c`
- Purpose: verifies predicate-test intrinsics returning scalars: `svptest_any`, `svptest_first`, and `svptest_last`.
- Important symbols/config: only `MODE_ATTR`; no overloaded-name macro because calls use the canonical ACLE names directly.
- Dependencies/integration: all three forms lower to scalar `i1` results from `llvm.aarch64.sve.ptest.{any,first,last}.nxv16i1`.
- Risks/study notes: useful for separating predicate-to-scalar queries from predicate-to-predicate transforms; regressions here would likely affect control-flow generation in user code relying on predicate conditions.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ptrue.c`
- Purpose: broad coverage for predicate-constructor intrinsics `svptrue_b*` and patterned `svptrue_pat_b*`.
- Important symbols/config: uses `MODE_ATTR` only; checks encode `SV_*` pattern enums as concrete `i32` immediates to `llvm.aarch64.sve.ptrue.*`.
- Dependencies/integration: `b8` returns the intrinsic result directly, while `b16/b32/b64` require `convert.to.svbool.*`; patterned constructors demonstrate mappings for `SV_POW2`, `SV_VL1`..`SV_VL256`, `SV_MUL4`, `SV_MUL3`, and `SV_ALL`.
- Risks/study notes: this file is effectively a table asserting Clang’s enum-to-immediate mapping; if those immediates change, many SVE predicate-creation call sites would silently alter semantics.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_qadd.c`
- Purpose: tests saturating add intrinsics for signed (`sqadd`) and unsigned (`uqadd`) vector forms plus scalar-splat `_n_*` variants.
- Important symbols/config: `SVE_ACLE_FUNC` covers overloaded and non-overloaded spellings; scalar forms broadcast the scalar operand before the intrinsic call.
- Dependencies/integration: direct vector forms lower to `llvm.aarch64.sve.{s,u}qadd.x.nxv*`; `_n_*` tests use `insertelement`/`shufflevector` splats rather than separate scalar intrinsics.
- Risks/study notes: signed vs unsigned behavior is distinguished entirely by intrinsic family selection; this is a good file for seeing how ACLE scalar-vector mixed ops are normalized into vector-vector IR.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_qdecb.c`
- Purpose: checks saturating decrement-by-byte-count intrinsics `svqdecb*` for scalar integer results with explicit pattern/count arguments.
- Important symbols/config: `SVE_ACLE_FUNC` toggles overloaded naming; pattern enums such as `SV_POW2`, `SV_VL1`, `SV_VL2`, `SV_VL3` are asserted as immediate operands to `sqdecb`/`uqdecb`.
- Dependencies/integration: lowerings use scalar intrinsics `llvm.aarch64.sve.{s,u}qdecb.n32/n64`; the second immediate is the predicate pattern, the third is the multiplier/count.
- Risks/study notes: there are no vector-result forms in this file, so it isolates the scalar-counter semantics of qdec byte operations; regressions usually show as wrong immediate encoding rather than type mismatches.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_qdecd.c`
- Purpose: tests saturating decrement-by-doubleword-count intrinsics for scalar counters and vector 64-bit data.
- Important symbols/config: same naming harness; pattern variants cover `SV_VL4`..`SV_VL16` in the visible cases.
- Dependencies/integration: scalar functions call `llvm.aarch64.sve.{s,u}qdecd.n32/n64`; vector forms call `llvm.aarch64.sve.{s,u}qdecd.nxv2i64`; the count argument remains an immediate.
- Risks/study notes: this file shows the split between scalar loop-counter style qdec and vector element-wise qdec on 64-bit lanes; the shared mnemonic hides materially different IR signatures.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_qdech.c`
- Purpose: checks saturating decrement-by-halfword-count intrinsics for scalar counters and 16-bit vector lanes.
- Important symbols/config: pattern immediates exercise `SV_VL32`, `SV_VL64`, `SV_VL128`, `SV_VL256`, `SV_MUL4`, and `SV_MUL3`.
- Dependencies/integration: scalar paths use `llvm.aarch64.sve.{s,u}qdech.n32/n64`; vector paths use `llvm.aarch64.sve.{s,u}qdech.nxv8i16`.
- Risks/study notes: good comparison point with `qdecb/qdecd/qdecw`; only the element-size-specific intrinsic family and vector lane type change, but the ACLE surface pattern is otherwise uniform.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_qdecp.c`
- Purpose: verifies saturating decrement-by-popcount/predicate-activity intrinsics `svqdecp*` for scalar counters and vector data.
- Important symbols/config: `SVE_ACLE_FUNC` covers many suffixed entrypoints, including scalar counter forms parameterized by predicate granularity `_b8/_b16/_b32/_b64`.
- Dependencies/integration: scalar-result forms lower to `llvm.aarch64.sve.{s,u}qdecp.n32/n64.nxv*i1`; vector-result forms lower to `llvm.aarch64.sve.{s,u}qdecp.nxv*i{16,32,64}` after converting `svbool_t` to the lane-width-specific predicate type.
- Risks/study notes: this file is the clearest example that predicate width is semantically significant for qdecp; bugs here can arise from using the wrong predicate packing even when the scalar/vector data type is otherwise correct.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_qdecw.c`
- Purpose: tests saturating decrement-by-word-count intrinsics for scalar counters and 32-bit vector data.
- Important symbols/config: visible pattern coverage includes `SV_ALL`, `SV_POW2`, `SV_VL1`..`SV_VL4`; the same macro harness is used as in other qdec files.
- Dependencies/integration: scalar forms call `llvm.aarch64.sve.{s,u}qdecw.n32/n64`; vector forms call `llvm.aarch64.sve.{s,u}qdecw.nxv4i32`.
- Risks/study notes: this file rounds out the qdec family by showing the 32-bit vector case; comparing it with `qdech` and `qdecd` highlights that only lane type and enum immediates vary, not the general lowering template.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_qincb.c`
- Purpose: checks saturating increment-by-byte-count scalar intrinsics `svqincb*`.
- Important symbols/config: same `MODE_ATTR` and overloaded-name machinery; pattern variants cover `SV_VL5`..`SV_VL8` in the visible functions.
- Dependencies/integration: lowerings use scalar `llvm.aarch64.sve.{s,u}qincb.n32/n64` intrinsics with immediate pattern and count operands.
- Risks/study notes: this is the increment-side counterpart to `qdecb`; only scalar forms are shown here, so it is best read as a frontend mapping test for encoded immediates and signed/unsigned intrinsic selection rather than as broad vector arithmetic coverage.
