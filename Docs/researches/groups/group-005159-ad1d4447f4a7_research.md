## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_pfalse.c`
- Purpose: codegen test for `svpfalse_c()`, validating the SVE2.1/SME lowering of an all-false predicate count form into LLVM IR.
- Important symbols/config: `ATTR` becomes `__arm_streaming` under `__ARM_FEATURE_SME`; `test_svpfalse_c` returns `svcount_t`. RUN lines cover C/C++, SVE2.1 and SME2, plus assembly-only acceptance.
- Dependencies: `arm_sve.h`; LLVM intrinsic `llvm.aarch64.sve.convert.from.svbool.taarch64.svcountt`; `opt` mem2reg/tailcallelim; FileCheck with C and mangled C++ names.
- Integration role: verifies Clang’s ACLE builtin maps `svpfalse_c()` to a zero `svbool` converted into target-specific `svcount_t`.
- Risks: narrow coverage, only one zero-producing path; it checks exact IR shape, so benign backend IR refactors can require test updates.
- Study notes: useful as the minimal example of `svbool` <-> `svcount_t` conversion and SME streaming attribute gating.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_pmov_to_pred.c`
- Purpose: validates `svpmov_lane_*` and `svpmov_*` ACLE forms that convert vector lanes into predicates.
- Important symbols/config: `SVE_ACLE_FUNC` abstracts overloaded vs non-overloaded names; `ATTR` switches among plain, `__arm_streaming`, and `__arm_streaming_compatible`; tests cover signed/unsigned 8/16/32/64-bit element types.
- Dependencies: `arm_sve.h`; intrinsics such as `llvm.aarch64.sve.pmov.to.pred.lane.*`, `...lane.zero.*`, and `llvm.aarch64.sve.convert.to.svbool.*`.
- Integration role: checks that Clang picks the element-width-specific predicate intrinsic and inserts `svbool` widening conversions for narrower predicate widths.
- Risks: immediate lane constants are hardcoded and only a few representative indices are exercised; no negative tests for invalid lanes or type mismatches.
- Study notes: contrast `_lane` with non-lane zero forms; 8-bit returns directly as `<vscale x 16 x i1>`, while larger widths require explicit conversion back to canonical `svbool_t`.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_pmov_to_vector.c`
- Purpose: tests the reverse direction of `pmov`: predicate-to-vector conversions, both merging (`_m`) and zeroing (`_z`) forms.
- Important symbols/config: `SVE_ACLE_FUNC(A1,A2,A3)` supports overloaded/non-overloaded naming; functions cover signed/unsigned 8/16/32/64-bit vector outputs.
- Dependencies: `arm_sve.h`; `llvm.aarch64.sve.convert.from.svbool.*`; `llvm.aarch64.sve.pmov.to.vector.lane.merging.*` and `...zeroing.*`.
- Integration role: verifies Clang lowers predicate masks into width-specific vector element generation, preserving merge/zero semantics.
- Risks: `_m` coverage starts at 16-bit forms in this file while `_z` includes 8-bit; exact IR shape is sensitive to conversion canonicalization.
- Study notes: merging variants take an existing vector plus converted predicate; zeroing variants are pure predicate-to-vector constructors.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_psel.c`
- Purpose: tests `svpsel_lane_b{8,16,32,64}` predicate-select builtins with plain `svbool_t` inputs.
- Important symbols/config: `ATTR` handles SME streaming compatibility; each function adds a constant bias to `idx` before the call to prove runtime index propagation.
- Dependencies: `arm_sve.h`; `llvm.aarch64.sve.psel.*`; `llvm.aarch64.sve.convert.from.svbool.*` for narrower predicate element widths.
- Integration role: ensures Clang chooses the correct width-specific `psel` intrinsic and converts secondary predicates when the logical lane size is wider than 8 bits.
- Risks: only positive-offset dynamic indices are checked; no constant-folding or bounds behavior is exercised.
- Study notes: `p1` always stays canonical `<vscale x 16 x i1>` in IR, while `p2` is width-narrowed for b16/b32/b64 forms.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_psel_svcount.c`
- Purpose: same `psel` family as above, but for `svcount_t` predicates, validating conversions through the target-specific count type.
- Important symbols/config: `ATTR` is `__arm_streaming` only under SME; duplicate RUN lines exercise SVE2.1 and SME2 C/C++ builds.
- Dependencies: `arm_sve.h`; `llvm.aarch64.sve.convert.to.svbool.taarch64.svcountt`; `...convert.from.svbool.taarch64.svcountt`; width-specific `psel` intrinsics.
- Integration role: checks ABI-relevant lowering of `svcount_t` values into predicate IR, selection, then conversion back to `svcount_t`.
- Risks: repeated RUN lines look redundant; only one direction and a small set of widths are validated.
- Study notes: this file is the clearest example that `svcount_t` is not a plain vector type in IR and must round-trip through dedicated conversion intrinsics.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_ptrue.c`
- Purpose: tests `svptrue_c{8,16,32,64}` builtins producing `svcount_t` all-true predicates.
- Important symbols/config: four tiny wrappers, one per lane width; SME toggles `ATTR` to `__arm_streaming`.
- Dependencies: `arm_sve.h`; LLVM intrinsics `llvm.aarch64.sve.ptrue.c8/c16/c32/c64`.
- Integration role: confirms direct builtin-to-intrinsic mapping without extra conversions or scaffolding.
- Risks: only happy-path generation is covered; no mixed feature combinations beyond SVE2.1/SME2 acceptance.
- Study notes: pair this with `pfalse.c` to understand the count-form predicate creation APIs.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_qcvtn.c`
- Purpose: tests saturating narrowing “x2” conversions from two source vectors packed into one narrower result.
- Important symbols/config: `SVE_ACLE_FUNC(A1,A2,A3,A4)` supports overloaded forms; functions cover signed->signed, unsigned->unsigned, and signed->unsigned narrowing from 32 to 16 bits.
- Dependencies: `arm_sve.h`; intrinsics `sqcvtn.x2`, `uqcvtn.x2`, and `sqcvtun.x2`.
- Integration role: validates tuple-like SVE ACLE aggregate arguments (`svint32x2_t`, `svuint32x2_t`) are coerced into two LLVM vector operands for the intrinsic call.
- Risks: only one source/destination width combination is present; no immediate arguments or boundary data behavior is checked.
- Study notes: useful for studying how ACLE tuple vector types are ABI-lowered in IR (`ZN_COERCE0/1`).

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_qrshr.c`
- Purpose: validates saturating rounded shift-right narrow “x2” operations.
- Important symbols/config: `SVE_ACLE_FUNC(A1,A2,A3,A4,A5)` composes names for overloaded and non-overloaded forms; tested builtins are `svqrshrn`, `svqrshrun`, all with immediate shift `16`.
- Dependencies: `arm_sve.h`; intrinsics `sqrshrn.x2`, `uqrshrn.x2`, `sqrshrun.x2`; SME/SVE feature combinations in RUN lines.
- Integration role: checks immediate shift arguments are passed through and tuple source aggregates are expanded correctly.
- Risks: only one immediate value and one width pair are covered; no diagnostic coverage for invalid shifts.
- Study notes: compare against `qcvtn.c`: both use x2 aggregate coercion, but this file adds immediate handling and signed/unsigned rounding variants.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_sclamp.c`
- Purpose: codegen test for signed clamp builtins `svclamp_s{8,16,32,64}`.
- Important symbols/config: `SVE_ACLE_FUNC` supports overloaded forms; `ATTR` handles SVE/SME streaming compatibility; all wrappers take three same-typed operands.
- Dependencies: `arm_sve.h`; `llvm.aarch64.sve.sclamp.*` intrinsics.
- Integration role: confirms straightforward element-width-specific lowering of the new SVE2.1 clamp operation.
- Risks: only signed variants appear; no unsigned clamp or mixed-width behavior is visible here.
- Study notes: one of the simpler arithmetic builtin tests; good baseline for comparing more complex predicate/count tests.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_set2_bool.c`
- Purpose: tests `svset2_b` tuple element replacement for `svboolx2_t`.
- Important symbols/config: `SVE_ACLE_FUNC` abstracts overloaded naming; functions replace index `0` and `1`.
- Dependencies: `arm_sve.h`; no target intrinsic, only LLVM aggregate construction via `insertvalue`.
- Integration role: validates Clang’s ABI lowering for boolean tuple aggregates and tuple-update builtins without backend-specific intrinsics.
- Risks: only in-range constant indices are tested; because this relies on aggregate IR shape, ABI representation changes would require broad test updates.
- Study notes: key example that some ACLE tuple operations are frontend aggregate manipulations, not dedicated AArch64 intrinsics.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_set4_bool.c`
- Purpose: same tuple-update coverage as `set2_bool`, but for four-lane boolean tuples `svboolx4_t`.
- Important symbols/config: tests replacement at indices `0`, `1`, and `3`; uses the same overloaded-form macro and streaming `ATTR`.
- Dependencies: `arm_sve.h`; LLVM `insertvalue` chains over a 4-element aggregate.
- Integration role: checks frontend lowering of larger SVE boolean tuple updates and stable ABI coercion ordering of tuple members.
- Risks: index `2` is not covered; test is IR-structure-specific rather than semantic-only.
- Study notes: useful to compare against `set2_bool` for aggregate layout scaling from x2 to x4.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_st1.c`
- Purpose: large coverage matrix for predicated `svst1` and `svst1_vnum` multi-vector stores (`x2`, `x4`) across integer, floating, and `mfloat8` element types.
- Important symbols/config: `SVE_ACLE_FUNC` supports overloaded forms; `ATTR` becomes `__arm_streaming` under SME; both direct and `vnum` offset forms are tested. `svcount_t` is the predicate/count input for all stores.
- Dependencies: `arm_sve.h`; store intrinsics `llvm.aarch64.sve.st1.pn.x{2,4}.*`; `llvm.vscale.i64()` plus pointer arithmetic for `vnum` cases.
- Integration role: verifies ACLE tuple store builtins lower to width- and arity-specific PN-store intrinsics, and that `vnum` addressing is scaled by vector-length bytes, not element count.
- Risks: this is broad but shallow; no load/store alias behavior or runtime correctness, only codegen shape. Floating `vnum` parameters are converted with `fptosi`, which is intentional here but easy to overlook.
- Study notes: the `vnum` tests are especially ABI/tooling relevant because they expose how scalable vector offsets become byte GEPs. `mfloat8` reuses `i8`-typed storage intrinsics in IR.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_st1_single.c`
- Purpose: tests single-vector “quadword” store builtins `svst1wq*` and `svst1dq*`, including `_vnum` variants.
- Important symbols/config: `SVE_ACLE_FUNC` abstracts overloaded names; `svst1wq_*` uses a predicate narrowed to `<vscale x 1 x i1>` and stores one `svuint32_t`/`svint32_t`/`svfloat32_t`; `svst1dq_*` does the same for 64-bit lanes. `vnum` is hardcoded to `1` for WQ and `-8` for DQ.
- Dependencies: `arm_sve.h`; `llvm.aarch64.sve.convert.from.svbool.nxv1i1`; `llvm.aarch64.sve.st1wq.*` and `st1dq.*`; `llvm.vscale.i64()` for address scaling.
- Integration role: checks the single-register SVE2.1 store builtins that are not tuple-based but still depend on scalable addressing and predicate narrowing.
- Risks: unusual negative `vnum` scaling in `st1dq_vnum_*` is only spot-checked through one constant; no non-constant `vnum` path is shown.
- Study notes: this file shows a distinct addressing model from tuple `st1`: `st1wq_vnum` scales by `vscale << 2`, while `st1dq_vnum` multiplies by `-64` bytes for the chosen constant.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_stnt1.c`
- Purpose: non-temporal counterpart to `st1.c`, covering `svstnt1` and `svstnt1_vnum` multi-vector stores for the same major type families.
- Important symbols/config: same `SVE_ACLE_FUNC` and SME `ATTR` pattern as `st1.c`; covers x2/x4 integer, float, and `mfloat8` stores plus `vnum` forms.
- Dependencies: `arm_sve.h`; `llvm.aarch64.sve.stnt1.pn.x{2,4}.*`; `llvm.vscale.i64()` and byte GEPs for vnum addressing.
- Integration role: ensures Clang selects the non-temporal PN-store intrinsic family rather than ordinary `st1`, while preserving the same scalable addressing rules.
- Risks: behavior distinction is purely intrinsic selection here; no cache-policy semantics can be validated at IR level. As in `st1.c`, floating `vnum` inputs are truncated via `fptosi`.
- Study notes: best studied alongside `st1.c`; the structure is nearly identical, making it easy to isolate the semantic delta as the `stnt1` intrinsic family selection.
