## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qadd.c`
- Purpose: exhaustive codegen test for SVE2 saturating add ACLE builtins `svqadd` across signed/unsigned element types, predication modes (`_m`, `_z`, `_x`), and scalar-splat forms (`_n_*`).
- Important symbols/configuration: `SVE_ACLE_FUNC` switches between full and overloaded spellings via `SVE_OVERLOADED_FORMS`; `RUN:` lines cover C/C++ and overloaded/non-overloaded modes under `+sve +sve2`; `CHECK`/`CPP-CHECK` assert emitted LLVM IR.
- Dependencies/integration: depends on `<arm_sve.h>` lowering to `llvm.aarch64.sve.sqadd.*` and `llvm.aarch64.sve.uqadd.*`; wider `svbool_t` is narrowed with `llvm.aarch64.sve.convert.from.svbool.*` for 16/32/64-bit lanes; `_z` forms materialize `select`-zeroing and `_n` forms materialize scalar splats with `insertelement`/`shufflevector`.
- Risks/study notes: strong coverage of predication semantics, but only valid cases are tested, so frontend diagnostics for bad overloads/immediates are not exercised here; stray `CHECKA-LABEL` comments in a few unsigned-32 tests are visible noise and are not referenced by any `RUN:` line.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qcadd.c`
- Purpose: verifies complex saturating add ACLE builtin `svqcadd` lowers correctly for signed 8/16/32/64-bit vectors.
- Important symbols/configuration: each function hardcodes rotation immediates `90` or `270`, testing the accepted quarter-turn encodings; uses the same `SVE_ACLE_FUNC` overloaded-form shim and C/C++ `RUN:` matrix.
- Dependencies/integration: checks mapping to `llvm.aarch64.sve.sqcadd.x.*`; no predicates are involved, so IR is a direct intrinsic call returning the same vector width.
- Risks/study notes: this file validates successful constant-immediate lowering only; invalid angles and non-constant arguments are not covered, so immediate-range enforcement is outside this test’s scope.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmlalb.c`
- Purpose: tests `svqdmlalb` family, the signed saturating doubling multiply-accumulate long “bottom” variant.
- Important symbols/configuration: covers widening destinations `s16/s32/s64`, scalar third-operand splat forms (`_n_*`), and lane forms for widened vector pairs with explicit lane indices (`0/7` for 16-bit sources, `0/3` for 32-bit sources).
- Dependencies/integration: checks lowering to `llvm.aarch64.sve.sqdmlalb.*` and `.lane.*`; scalar forms rely on `insertelement` plus `shufflevector` splats; no predication path is present.
- Risks/study notes: useful for studying SVE2 widening semantics from narrow inputs to wider accumulators; lane coverage hits boundary values but not invalid lanes or diagnostics.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmlalbt.c`
- Purpose: validates `svqdmlalbt`, the signed saturating doubling multiply-accumulate long bottom/top mixed-half variant.
- Important symbols/configuration: same structure as `qdmlalb`, but using the `bt` opcode family; includes plain vector forms and scalar-splat `_n_*` forms for `s16/s32/s64`.
- Dependencies/integration: expects direct lowering to `llvm.aarch64.sve.sqdmlalbt.*`; scalar forms again show Clang’s splat construction before the intrinsic call.
- Risks/study notes: narrower than `qdmlalb.c` because there are no lane forms here; it verifies naming/lowering coverage for this opcode family, not argument validation behavior.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmlalt.c`
- Purpose: tests `svqdmlalt`, the signed saturating doubling multiply-accumulate long “top” variant.
- Important symbols/configuration: covers widening vector forms, scalar `_n_*` forms, and lane-indexed variants with boundary lane values (`0/7` for 16-bit, `0/3` for 32-bit).
- Dependencies/integration: checks `llvm.aarch64.sve.sqdmlalt.*` and `.lane.*` emission; scalar variants confirm Clang rewrites scalar operands into broadcast vectors before lowering.
- Risks/study notes: complements `qdmlalb.c` by checking the alternate half selection; together they show how ACLE surface names map onto distinct SVE2 intrinsics.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmlslb.c`
- Purpose: validates `svqdmlslb`, the signed saturating doubling multiply-subtract long “bottom” variant.
- Important symbols/configuration: includes widening vector, scalar `_n_*`, and lane forms across `s16/s32/s64`; lane tests again use edge legal indices.
- Dependencies/integration: asserts lowering to `llvm.aarch64.sve.sqdmlslb.*` and `.lane.*`; broadcast patterns for scalar forms mirror the accumulate-long tests.
- Risks/study notes: this file mainly distinguishes subtract-long lowering from accumulate-long lowering; it does not test semantic differences beyond intrinsic selection in IR.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmlslbt.c`
- Purpose: covers `svqdmlslbt`, the mixed bottom/top signed saturating doubling multiply-subtract long variant.
- Important symbols/configuration: tests `s16/s32/s64` vector and `_n_*` scalar forms only; uses the standard overloaded-form macro and four `RUN:` combinations.
- Dependencies/integration: expects `llvm.aarch64.sve.sqdmlslbt.*` calls; scalar operands are explicitly splatted in IR before the intrinsic.
- Risks/study notes: no lane coverage here, so this file is narrower than the related `qdmlslb`/`qdmlslt` tests; its main value is opcode-family coverage.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmlslt.c`
- Purpose: tests `svqdmlslt`, the signed saturating doubling multiply-subtract long “top” variant.
- Important symbols/configuration: includes widening vector, scalar `_n_*`, and lane variants for `s16/s32/s64`, with legal boundary lane indices.
- Dependencies/integration: checks emission of `llvm.aarch64.sve.sqdmlslt.*` and `.lane.*`; splat generation is identical to sibling long-op tests.
- Risks/study notes: together with the `b/bt` files, this forms a visible matrix over half-selection and add/subtract behavior; failures here would typically mean builtin-to-intrinsic mapping drift.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmulh.c`
- Purpose: verifies signed saturating doubling multiply-high builtin `svqdmulh`.
- Important symbols/configuration: covers plain vector forms, scalar `_n_*` splat forms, and lane forms for `s16/s32/s64`; lane bounds tested are `0/7`, `0/3`, and `0/1`.
- Dependencies/integration: expects direct lowering to `llvm.aarch64.sve.sqdmulh.*` and `.lane.*`; scalar variants exercise Clang’s broadcast construction.
- Risks/study notes: no predication paths exist here, so the test is focused on arithmetic opcode selection and lane-immediate handling rather than mask semantics.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmullb.c`
- Purpose: tests signed saturating doubling multiply-long “bottom” builtin `svqdmullb`.
- Important symbols/configuration: verifies widening results `s16/s32/s64`, scalar `_n_*` forms, and lane forms for the widened multiply-long family.
- Dependencies/integration: checks lowering to `llvm.aarch64.sve.sqdmullb.*` and `.lane.*`; source vectors are narrower than destination vectors, making widening visible in the intrinsic signatures.
- Risks/study notes: good file for studying SVE2 widening multiply naming conventions; it only covers valid lane constants and success paths.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmullt.c`
- Purpose: validates signed saturating doubling multiply-long “top” builtin `svqdmullt`.
- Important symbols/configuration: same matrix as `qdmullb` but for top-half selection; includes vector, scalar `_n_*`, and lane forms.
- Dependencies/integration: asserts lowering to `llvm.aarch64.sve.sqdmullt.*` and `.lane.*`; scalar operands are broadcast before the intrinsic call.
- Risks/study notes: paired with `qdmullb.c`, this confirms that half-selection affects intrinsic spelling only at IR level in these tests; no negative tests for lane validation appear.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qneg.c`
- Purpose: checks predicated signed saturating negate builtin `svqneg`.
- Important symbols/configuration: covers `_z`, `_m`, and `_x` forms for `s8/s16/s32/s64`; `_z` passes zero inactive values, `_m` passes an explicit inactive vector, and `_x` passes `undef`.
- Dependencies/integration: lowering targets `llvm.aarch64.sve.sqneg.*`; for 16/32/64-bit forms, `svbool_t` is narrowed with `convert.from.svbool`; unlike `qadd`, zeroing behavior is encoded via the intrinsic’s inactive argument rather than a separate `select`.
- Risks/study notes: strong study example for ACLE predication policies mapping into LLVM inactive operands; unsigned negate and diagnostic cases are intentionally absent.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrdcmlah.c`
- Purpose: verifies signed saturating rounded doubling complex multiply-accumulate with rotation, `svqrdcmlah`.
- Important symbols/configuration: tests all legal rotations `0/90/180/270`; lane forms add both a lane index and a rotation immediate, exercising two immediate operands in one builtin.
- Dependencies/integration: checks lowering to `llvm.aarch64.sve.sqrdcmlah.x.*` and `.lane.x.*`; no predicates are involved, so the IR is a direct call with immediates embedded.
- Risks/study notes: valuable for immediate-encoding study because rotation legality is central here; invalid rotations or non-constant rotations are not tested.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrdmlah.c`
- Purpose: tests signed saturating rounded doubling multiply-accumulate high builtin `svqrdmlah`.
- Important symbols/configuration: covers vector forms, scalar `_n_*` forms, and lane forms across all signed widths; lane tests hit low/high legal values per element width.
- Dependencies/integration: expects `llvm.aarch64.sve.sqrdmlah.*` and `.lane.*` intrinsics; scalar third operands are broadcast in IR before lowering.
- Risks/study notes: this is a conventional arithmetic-codegen check, unlike `qrdcmlah` which also exercises rotation immediates; it primarily guards builtin naming and widening/overload resolution.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrdmlsh.c`
- Purpose: validates signed saturating rounded doubling multiply-subtract high builtin `svqrdmlsh`.
- Important symbols/configuration: same coverage shape as `qrdmlah`: vector, scalar `_n_*`, and lane forms for `s8/s16/s32/s64`.
- Dependencies/integration: checks mapping to `llvm.aarch64.sve.sqrdmlsh.*` and `.lane.*`; scalar forms again expose Clang’s broadcast lowering.
- Risks/study notes: mainly distinguishes subtract-high from accumulate-high intrinsic selection; success-only coverage means frontend constraint enforcement is not visible.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrdmulh.c`
- Purpose: tests signed saturating rounded doubling multiply-high builtin `svqrdmulh`.
- Important symbols/configuration: includes vector, scalar `_n_*`, and lane forms for all signed widths; lane indices cover legal extremes (`7`, `3`, `1` where applicable).
- Dependencies/integration: asserts lowering to `llvm.aarch64.sve.sqrdmulh.*` and `.lane.*`; scalar variants use explicit splat IR construction.
- Risks/study notes: complements `qdmulh.c` by covering rounded instead of unrounded multiply-high; together they are a clear reference for the `sqdmulh` vs `sqrdmulh` LLVM intrinsic split.
