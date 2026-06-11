## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-vls-subscript-ops.c`
- Purpose: CodeGen test for fixed-length SVE vector subscripting with `arm_sve_vector_bits(512)` types. It verifies that `a[b]` on fixed SVE typedefs lowers through `llvm.vector.extract.*` from scalable SVE IR into fixed-width vectors, then `extractelement`.
- Important symbols/config: `N 512`; `fixed_*_t` typedefs over `svint*`, `svuint*`, `svfloat*`, `svbool_t`; run line fixes `vscale` to 4 and pipes IR through `opt -passes=sroa` before `FileCheck`.
- Dependencies/integration/risks/study notes: Depends on `<arm_sve.h>`, AArch64 SVE target registration, and stable LLVM intrinsic names. Coverage is only reads for integer/float element types shown; `fixed_bool_t` is defined but unused. Good study point for how Clang bridges scalable ABI values into fixed-length vector semantics.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve.c`
- Purpose: Sanity test for raw builtin SVE types (`__SVInt8_t`, `__SVFloat32_t`, etc.) in globals and locals, checking stack/global LLVM IR types and alignment.
- Important symbols/config: Global `__SVInt8_t *ptr`; `test_locals` declares signed, unsigned, float, `__SVMfloat8_t`, `__SVBfloat16_t`, and `__SVBool_t`. `CHECK` lines assert exact `<vscale x ...>` layouts and `alloca` alignment.
- Dependencies/integration/risks/study notes: This is low-level frontend type-lowering coverage, not ACLE builtin coverage. Risk is sensitivity to ABI/layout changes for newer element types like `mfloat8`/`bfloat16`. Useful as a baseline map from frontend builtin names to LLVM scalable vector forms.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_aba.c`
- Purpose: Verifies ACLE `svaba*` absolute-difference-and-accumulate intrinsics for signed/unsigned element widths and scalar `_n_` forms.
- Important symbols/config: Shared `SVE_ACLE_FUNC` macro supports both canonical and `SVE_OVERLOADED_FORMS`; run lines test C and C++, latest ABI compatibility, `+sve +sve2`, and `-O1`. `_n_` variants check scalar splat via `insertelement` + `shufflevector`.
- Dependencies/integration/risks/study notes: Depends entirely on `<arm_sve.h>` mapping to `llvm.aarch64.sve.saba/uaba.*`. Integration role is intrinsic-name/overload resolution coverage. Risk is brittleness to intrinsic renaming or frontend scalar-lane broadcast strategy changes.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_abalb.c`
- Purpose: Tests widening absolute-difference-accumulate using bottom halves, `svabalb*`, across signed/unsigned widening chains.
- Important symbols/config: Functions widen `8->16`, `16->32`, `32->64`; `_n_` forms validate scalar broadcast of the narrower addend. FileCheck expects `llvm.aarch64.sve.sabalb/uabalb.*`.
- Dependencies/integration/risks/study notes: Coverage is specifically for bottom-half lane selection and widening result type formation. Good study note: result vector width in lanes halves as element width doubles. Risk is easy confusion with `abalt` sibling tests; this file is the “bottom half” path.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_abalt.c`
- Purpose: Companion to `abalb`, validating top-half widening absolute-difference-accumulate via `svabalt*`.
- Important symbols/config: Same macro/run harness as other ACLE tests; checks `llvm.aarch64.sve.sabalt/uabalt.*` and scalar `_n_` broadcasts.
- Dependencies/integration/risks/study notes: Integration value is distinguishing top-half lowering from bottom-half lowering while preserving overload behavior in C and C++. Risk is accidental duplication drift with `abalb`; study these two together to understand lane-half selection families.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_abdlb.c`
- Purpose: Tests widening absolute-difference bottom-half intrinsics `svabdlb*`, which return widened differences without an accumulator operand.
- Important symbols/config: Signed/unsigned variants across `8->16`, `16->32`, `32->64`; `_n_` forms splat the second operand scalar. FileCheck targets `llvm.aarch64.sve.sabdlb/uabdlb.*`.
- Dependencies/integration/risks/study notes: Good contrast with `aba/abalb`: same widening theme but two-operand difference result. Risk is that the scalar operand position matters here; this file only exercises scalar second-operand forms.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_abdlt.c`
- Purpose: Top-half counterpart for widening absolute-difference, checking `svabdlt*`.
- Important symbols/config: Same signed/unsigned and `_n_` matrix, but FileCheck expects `llvm.aarch64.sve.sabdlt/uabdlt.*`.
- Dependencies/integration/risks/study notes: Integration role is half-selection correctness for widening difference intrinsics. Study alongside `abdlb` to separate bottom/top semantics; risk is mostly maintenance duplication.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_adalp.c`
- Purpose: Tests pairwise add-and-accumulate long intrinsics `svadalp*` with predicate policies `_z`, `_m`, `_x`.
- Important symbols/config: Predicates are converted from full `svbool_t` to lane-width-specific masks using `llvm.aarch64.sve.convert.from.svbool.*`; `_z` explicitly zeroes inactive accumulator lanes with `select`, while `_m`/`_x` pass `op1` directly. Checks signed `sadalp` and unsigned `uadalp`.
- Dependencies/integration/risks/study notes: This file is valuable for predicate-policy lowering, not just intrinsic selection. Risk is semantic drift between `_m` and `_x` being invisible at IR level here; both lower identically in these checks.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_adclb.c`
- Purpose: Verifies unsigned add-with-carry long bottom-half intrinsic `svadclb*`.
- Important symbols/config: Only `u32` and `u64` forms exist here; `_n_` variants splat the third operand and check `llvm.aarch64.sve.adclb.*`.
- Dependencies/integration/risks/study notes: Integration role is narrow but ABI-relevant: correct scalar/vector overload dispatch and intrinsic naming for carry-propagating arithmetic. No predicate forms are covered.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_adclt.c`
- Purpose: Top-half variant coverage for add-with-carry long, `svadclt*`.
- Important symbols/config: Mirrors `adclb` but expects `llvm.aarch64.sve.adclt.*`; includes scalar `_n_` third-operand broadcasts.
- Dependencies/integration/risks/study notes: Main study value is bottom vs top family distinction for carry long ops. Like `adclb`, coverage is limited to unsigned widths supported by the ACLE surface.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_addhnb.c`
- Purpose: Tests narrowing add-high bottom intrinsics `svaddhnb*`, which combine wide operands and return narrowed bottom-half results.
- Important symbols/config: Signed/unsigned `16->8`, `32->16`, `64->32` plus `_n_` scalar forms; FileCheck expects `llvm.aarch64.sve.addhnb.*`.
- Dependencies/integration/risks/study notes: Integration role is type-shape verification for narrowing operations. Study note: result vector doubles lane count as element width narrows. Risk is confusion with `addhnt`, which reuses an existing narrow destination vector.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_addhnt.c`
- Purpose: Covers narrowing add-high top with an existing narrow destination, `svaddhnt*`.
- Important symbols/config: First operand is already narrow and is updated with narrowed high-half results from the two wider operands; scalar `_n_` forms broadcast the third wide operand. Checks `llvm.aarch64.sve.addhnt.*`.
- Dependencies/integration/risks/study notes: Integration value is ensuring operand ordering and mixed-width signature lowering. Risk is easy misread versus `addhnb`; this one has three operands and preserves a narrow seed/result vector.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_addlb.c`
- Purpose: Tests widening add-long bottom intrinsics `svaddlb*`.
- Important symbols/config: Signed/unsigned matrices for `8->16`, `16->32`, `32->64`, plus scalar `_n_` forms. FileCheck uses `llvm.aarch64.sve.saddlb/uaddlb.*`.
- Dependencies/integration/risks/study notes: This is straightforward widening arithmetic coverage and a common reference pattern for half-select intrinsics. Study together with `addlt` for bottom/top distinction and with `addwb` for “wide add into existing accumulator” semantics.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_addlbt.c`
- Purpose: Tests `svaddlbt*`, the bottom/top mixed-name variant that widens using the top half selection family.
- Important symbols/config: Only signed forms are present in the visible chunk; `_n_` scalar variants broadcast the second operand. Checks `llvm.aarch64.sve.saddlbt.*`.
- Dependencies/integration/risks/study notes: Integration role is very specific opcode selection. Because only signed forms are shown, do not infer unsigned counterparts from this prompt. Naming is easy to confuse with `addlb` and `addlt`; the test exists to pin that distinction down.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_addlt.c`
- Purpose: Top-half widening add-long coverage via `svaddlt*`.
- Important symbols/config: Signed and unsigned width chains plus `_n_` forms; FileCheck matches `llvm.aarch64.sve.saddlt/uaddlt.*`.
- Dependencies/integration/risks/study notes: This is the top-half sibling of `addlb`. Maintenance risk is large repetition across these arithmetic-family files, but that repetition is intentional for exhaustive ACLE surface checking.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_addp.c`
- Purpose: Tests pairwise add intrinsics `svaddp*` for integer and floating-point types under predicate policies `_m` and `_x`.
- Important symbols/config: Integer `i8` uses full `svbool_t` directly; wider integer and FP types convert predicates with `convert.from.svbool`. Checks integer `llvm.aarch64.sve.addp.*` and FP `llvm.aarch64.sve.faddp.*`.
- Dependencies/integration/risks/study notes: Good study file for predicate width adaptation across element sizes. As in `adalp`, `_m` and `_x` lower identically here, so semantic differences are not visible in this IR-level test.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_addwb.c`
- Purpose: Covers widening add-to-wide accumulator using bottom-half narrow inputs, `svaddwb*`.
- Important symbols/config: Signed/unsigned `saddwb/uaddwb` across `8->16`, `16->32`, `32->64`; `_n_` forms splat the narrow second operand.
- Dependencies/integration/risks/study notes: Integration role is mixed-width two-operand lowering where result width matches the accumulator. Study note: unlike `addlb`, the first operand is already widened. Risk is confusion with `addwt`, which selects the top half.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_addwt.c`
- Purpose: Top-half variant of wide-accumulate add, `svaddwt*`.
- Important symbols/config: Same width ladder and scalar `_n_` coverage as `addwb`, but FileCheck expects `llvm.aarch64.sve.saddwt/uaddwt.*`.
- Dependencies/integration/risks/study notes: Integration value is opcode discrimination for top-half selection while preserving mixed-width signatures. Best studied as the direct sibling of `addwb`.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_aesd.c`
- Purpose: Verifies AES decrypt round intrinsic `svaesd_u8` for SVE and SME-streaming-enabled builds.
- Important symbols/config: Run lines cover `+sve +sve-aes` and `+sme +ssve-aes`; `STREAMING` expands to `__arm_streaming` only under `__ARM_FEATURE_SME`. FileCheck expects `llvm.aarch64.sve.aesd`.
- Dependencies/integration/risks/study notes: Integration role is feature gating plus attribute compatibility, not overload breadth. Only `svuint8_t` is tested because AES operates on byte vectors.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_aese.c`
- Purpose: Companion test for AES encrypt round intrinsic `svaese_u8`.
- Important symbols/config: Same SVE/SME dual run matrix and conditional `STREAMING` attribute pattern as `aesd`; checks `llvm.aarch64.sve.aese`.
- Dependencies/integration/risks/study notes: Useful for confirming that SME streaming mode accepts the same ACLE surface when `ssve-aes` is enabled. Scope is intentionally minimal: one opcode, one element type.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_aesimc.c`
- Purpose: Tests AES inverse mix-columns intrinsic `svaesimc_u8`.
- Important symbols/config: Run lines require both `+sve2 +sve-aes` or `+sme +ssve-aes`; conditional `STREAMING` attribute mirrors other AES files. FileCheck expects single-operand `llvm.aarch64.sve.aesimc`.
- Dependencies/integration/risks/study notes: Integration role is single-operand crypto intrinsic lowering plus streaming acceptance. Because only codegen is checked, no semantic validation of AES state layout occurs here.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_aesmc.c`
- Purpose: Tests AES mix-columns intrinsic `svaesmc_u8`.
- Important symbols/config: Uses `MODE_ATTR` instead of `STREAMING`, but same conditional SME attribute idea; run lines cover SVE AES and SME SSVE-AES. Checks `llvm.aarch64.sve.aesmc`.
- Dependencies/integration/risks/study notes: Mostly identical structure to `aesimc`; the integration value is making sure both crypto transforms are accepted under the same feature model. Naming differences in helper macros are cosmetic but slightly inconsistent across files.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_bcax.c`
- Purpose: Verifies bit clear and XOR intrinsic `svbcax*` for signed/unsigned vectors and scalar `_n_` third operands.
- Important symbols/config: Full width matrix `8/16/32/64`; `_n_` variants splat `op3`. FileCheck expects `llvm.aarch64.sve.bcax.*`.
- Dependencies/integration/risks/study notes: Integration role is generic bitwise intrinsic lowering with both signed and unsigned ACLE spellings mapping to the same underlying integer-vector opcode family. Good study file for seeing ACLE signedness as a type-system distinction rather than opcode distinction.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_bdep.c`
- Purpose: Tests bit deposit intrinsics `svbdep*` under `+sve-bitperm`, including SME streaming acceptance and scalar `_n_` forms.
- Important symbols/config: Run lines include positive SME case with `+ssve-bitperm` and a negative compile-only SME case without it. `STREAMING` is conditional on `__ARM_FEATURE_SME`. FileCheck targets `llvm.aarch64.sve.bdep.x.*`.
- Dependencies/integration/risks/study notes: This file is as much a feature-gating test as a codegen test. The negative `not %clang_cc1 ...` run is important: it proves the intrinsic is rejected in streaming mode unless the subfeature is enabled.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_bext.c`
- Purpose: Companion test for bit extract intrinsics `svbext*`, again with streaming-mode feature gating and scalar `_n_` coverage.
- Important symbols/config: Same run structure and `STREAMING` macro as `bdep`; checks `llvm.aarch64.sve.bext.x.*` for `u8/u16/u32/u64`.
- Dependencies/integration/risks/study notes: Integration role mirrors `bdep`: correct intrinsic selection plus compile-time acceptance/rejection under SME feature combinations. Study `bdep` and `bext` together as the bit-permute pair.
