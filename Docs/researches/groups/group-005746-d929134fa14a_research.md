## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vqrdmulhq.c`
- Purpose: CodeGen test for Arm MVE saturating rounding doubling multiply-high intrinsics across vector, predicated, scalar-lane, and predicated-scalar-lane forms.
- Important symbols/config: `test_vqrdmulhq_*`, `test_vqrdmulhq_m_*`, `test_vqrdmulhq_n_*`, `test_vqrdmulhq_m_n_*`; dual build modes via `POLYMORPHIC`; `thumbv8.1m.main-none-none-eabi`, `+mve.fp`, `-mfloat-abi hard`, `mem2reg`.
- Dependencies: `<arm_mve.h>`; LLVM intrinsics `llvm.arm.mve.vqrdmulh.*`, `llvm.arm.mve.qrdmulh.predicated.*`, and predicate materialization via `llvm.arm.mve.pred.i2v.*`.
- Integration role: Verifies Clang lowers typed and overloaded MVE APIs to the correct signed element-width-specific IR, including scalar broadcast via `insertelement`/`shufflevector`.
- Risks: This file only covers signed `s8/s16/s32`; correctness of unsigned or other variants is not visible here. Predicate handling depends on exact `mve_pred16_t` widening and inactive-lane semantics.
- Study notes: Predicated forms keep `inactive` lanes; `_n_` variants become vector splats before the arithmetic intrinsic; unpredicated forms use `vqrdmulh`, predicated forms switch to `qrdmulh.predicated`.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vqsubq.c`
- Purpose: Checks saturating subtract lowering for MVE integer vectors, including signed/unsigned behavior, predicated forms, and scalar broadcast forms.
- Important symbols/config: `test_vqsubq_*`, `test_vqsubq_m_*`, `test_vqsubq_n_*`, `test_vqsubq_m_n_*`; `POLYMORPHIC` overload path; same MVE FP target setup as other files.
- Dependencies: `<arm_mve.h>`; scalar/vector saturation intrinsics `llvm.ssub.sat.*`, `llvm.usub.sat.*`; predicated lowering via `llvm.arm.mve.qsub.predicated.*` plus `llvm.arm.mve.pred.i2v.*`.
- Integration role: Confirms Clang selects signedness correctly, encoded in the `i32 0/1` mode operand for predicated `qsub`, and emits scalar splats for `_n_` interfaces.
- Risks: Coverage is sampled, not exhaustive: only a few widths/types per family are tested. Miscompiles in untested signed/unsigned width combinations would not be caught here.
- Study notes: Unpredicated integer saturation maps directly to generic LLVM sat-sub intrinsics, while predicated MVE forms use Arm-specific intrinsics with an explicit signedness flag.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vrev.c`
- Purpose: Verifies byte/halfword/word reversal intrinsics for MVE, both as pure shuffles and as predicated `m`/`x` forms.
- Important symbols/config: `vrev16q_*`, `vrev32q_*`, `vrev64q_*` and matching `_m_` / `_x_` tests; second run uses `mem2reg,sroa,early-cse<>` for polymorphic mode.
- Dependencies: `<arm_mve.h>`; plain IR uses `shufflevector`; predicated forms use `llvm.arm.mve.vrev.predicated.*` with immediate widths `16/32/64` and predicate conversion intrinsics.
- Integration role: Ensures Clang folds non-predicated reversals into canonical lane shuffles and uses the correct predicated intrinsic shape for masked and “don’t care inactive” APIs.
- Risks: `_x_` forms intentionally use `undef` inactive lanes, so tests rely on that exact ABI/semantic choice; changes in canonical IR around `undef` could require updates.
- Study notes: This file is useful for distinguishing three behaviors: direct shuffle for unconditional ops, `inactive` passthrough for `_m`, and `undef` inactive lanes for `_x`.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vrhaddq.c`
- Purpose: Tests rounding halving add intrinsics in MVE for selected signed/unsigned widths and masked/unmasked variants.
- Important symbols/config: `test_vrhaddq_*`, `test_vrhaddq_m_*`, `test_vrhaddq_x_*`; signedness encoded by final immediate `i32 0/1`.
- Dependencies: `<arm_mve.h>`; `llvm.arm.mve.vrhadd.*` and `llvm.arm.mve.rhadd.predicated.*`; predicate conversion via `llvm.arm.mve.pred.i2v.*`.
- Integration role: Confirms Clang lowers typed and polymorphic APIs to the same intrinsic families and preserves inactive-lane policy differences between `_m` and `_x`.
- Risks: Only a subset of widths/types is exercised. There is no scalar `_n_` coverage here, so scalar broadcast lowering for this family is not validated in this file.
- Study notes: Unmasked forms call `vrhadd`; predicated ones call `rhadd.predicated` with signedness as an explicit operand and either `inactive` or `undef` as the final vector.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vrmulhq.c`
- Purpose: Covers rounding multiply-high MVE intrinsics for representative signed/unsigned widths and predicated/unpredicated APIs.
- Important symbols/config: `test_vrmulhq_*`, `test_vrmulhq_m_*`, `test_vrmulhq_x_*`; note the final function name `test_vrmulhq_m_u32` actually exercises `vrmulhq_x_u32`.
- Dependencies: `<arm_mve.h>`; `llvm.arm.mve.vrmulh.*` and `llvm.arm.mve.rmulh.predicated.*`; predicate conversion helpers.
- Integration role: Verifies lowering to the right signedness-specific intrinsic encoding, again using `i32 0/1` to distinguish signed vs unsigned predicated behavior.
- Risks: The last test’s C function name suggests masked `_m`, but its body and checks are for `_x`; that naming inconsistency can confuse maintenance even if the FileCheck content is correct.
- Study notes: Compare with `vqrdmulhq.c`: this file tests rounding multiply-high without saturation/doubling, so the intrinsic names change from `vqrdmulh/qrdmulh` to `vrmulh/rmulh`.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vrnd.c`
- Purpose: Extensive MVE floating-point rounding test matrix covering multiple rounding modes, strict vs non-strict FP, and masked `_m` / `_x` forms.
- Important symbols/config: `vrnda`, `vrndm`, `vrndp`, `vrnd`, `vrndx`, `vrndn`; four RUN lines combine normal vs `POLYMORPHIC` and non-strict vs `-frounding-math -fexperimental-strict-floating-point`; check prefixes `CHECK-NOSTRICT` and `CHECK-STRICT`.
- Dependencies: `<arm_mve.h>`; generic LLVM FP intrinsics in non-strict mode (`round`, `floor`, `ceil`, `trunc`, `rint`, `roundeven`) and Arm MVE-specific `vrint*` intrinsics in strict or predicated cases; predicate conversion intrinsics.
- Integration role: Validates Clang’s policy choice between generic math intrinsics and Arm target intrinsics when strict FP semantics are enabled, plus correct predicated lowering for half and float vectors.
- Risks: Strictness is modeled by intrinsic selection and attached attributes only; this file does not check end-to-end exception behavior beyond IR form. Large surface area also makes it sensitive to benign canonicalization changes.
- Study notes: `vrndn` is special here: both strict and non-strict use `llvm.roundeven.*`; most other operations swap from generic LLVM intrinsics to MVE `vrint*` intrinsics under strict FP.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vshlc.c`
- Purpose: Tests MVE shift-left-with-carry intrinsics, including pointer-carried state updates and predicated variants.
- Important symbols/config: `test_vshlcq_{s,u}{8,16,32}` and `_m_` forms; immediate shift amounts vary per test and are checked as constants; target uses `+mve` rather than `+mve.fp`.
- Dependencies: `<arm_mve.h>`; `llvm.arm.mve.vshlc.*` and `llvm.arm.mve.vshlc.predicated.*`; explicit `load`/`store` around the `uint32_t *b` carry operand; predicate conversion intrinsics for masked cases.
- Integration role: Confirms Clang models the intrinsic as returning `{ i32, vector }`, writes the carry-out back through the pointer, and extracts the vector result correctly.
- Risks: Pointer side effects are central; any ABI or aliasing change around how `b` is treated would break these tests. The tests hard-code constant shift counts but do not explore invalid/immediate-boundary behavior.
- Study notes: This file is a good example of an intrinsic lowered to an aggregate return plus memory update, not a plain vector result.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vsubq.c`
- Purpose: Tests ordinary MVE subtraction for integer and floating vector types, with attention to strict FP mode and predicated/scalar forms.
- Important symbols/config: `test_vsubq_*`, `_m_*`, `_x_*`, `_n_*`, `_m_n_*`, `_x_n_*`; RUN matrix toggles `POLYMORPHIC` and strict FP; optimization pass is `sroa`.
- Dependencies: `<arm_mve.h>`; plain integer lowering uses IR `sub`, non-strict FP uses `fsub`, strict FP uses `llvm.arm.mve.vsub.*`; predicated variants use `llvm.arm.mve.sub.predicated.*`; scalar forms rely on broadcast shuffles.
- Integration role: Shows how Clang keeps integer/non-strict float ops generic when possible but switches floating subtraction to target intrinsics under strict semantics, even for predicated and scalar-broadcast variants.
- Risks: Only selected type combinations are present, so behavior for many other vector widths is unverified here. Strict-mode expectations depend on attribute numbering and exact intrinsic choice.
- Study notes: The contrast between `u32` integer `sub` and `f16/f32` strict intrinsics is the main design signal in this file.

## `sources/llvm-project/clang/test/CodeGen/arm-neon-directed-rounding-constrained.c`
- Purpose: Validates NEON directed-rounding intrinsics under unconstrained and strict FP-exception modes, at both IR and final assembly levels.
- Important symbols/config: Two functions, `test_vrndi_f32` and `test_vrndiq_f32`; multiple RUN lines cover Arm32/AArch64 IR and `llc` output; strict mode enabled via `-ffp-exception-behavior=strict` and `-fexperimental-strict-floating-point`.
- Dependencies: `<arm_neon.h>`; unconstrained IR uses `llvm.nearbyint.*`, constrained IR uses `llvm.experimental.constrained.nearbyint.*`; assembly checks expect `vrintr.f32` on Arm32 and `frinti` on AArch64.
- Integration role: Bridges frontend intrinsic lowering, middle-end constrained-FP representation, and backend opcode selection for the same semantic operation.
- Risks: This file focuses only on `vrndi`; other directed-rounding intrinsics are not covered. Backend assembly patterns are target- and canonicalization-sensitive.
- Study notes: This is the clearest file in the set for seeing how strict FP changes IR contract from ordinary math intrinsics to constrained intrinsics.

## `sources/llvm-project/clang/test/CodeGen/arm-neon-directed-rounding.c`
- Purpose: Broad NEON directed-rounding CodeGen coverage for scalar and vector float32 intrinsics across A32 and A64.
- Important symbols/config: Tests `vrnda`, `vrndm`, `vrndn`, `vrndp`, `vrndx`, `vrnd`, `vrndi` in 2-lane and 4-lane forms, plus scalar `vrndns_f32`; autogenerated FileCheck patterns distinguish A32 vs A64.
- Dependencies: `<arm_neon.h>`; LLVM intrinsics `round`, `floor`, `roundeven`, `ceil`, `rint`, `trunc`, `nearbyint`; many A32 checks include extra bitcasts to `<8 x i8>` / `<16 x i8>`.
- Integration role: Confirms frontend lowering for legacy NEON APIs and highlights target-specific IR shape differences: A32 often preserves more bitcast noise than A64 after the same optimization passes.
- Risks: The test checks exact IR structure, including redundant bitcasts on A32; optimizer changes could require bulk regeneration without any semantic bug.
- Study notes: Compare this file with the constrained variant: same rounding families, but here the focus is unconstrained lowering and A32/A64 IR-shape differences rather than strict FP.

## `sources/llvm-project/clang/test/CodeGen/arm-neon-dot-product.c`
- Purpose: Tests Armv8.2-A dot-product intrinsics for signed/unsigned and lane/broadcast variants.
- Important symbols/config: `vdot_*`, `vdotq_*`, `vdot_lane_*`, `vdotq_lane_*`; target requires `-target-feature +dotprod` and `cortex-a75`.
- Dependencies: `<arm_neon.h>`; LLVM intrinsics `llvm.arm.neon.udot.*` and `llvm.arm.neon.sdot.*`; lane variants use `bitcast` plus `shufflevector` to replicate the chosen 32-bit lane before the dot-product call.
- Integration role: Ensures Clang emits native dot-product intrinsics rather than scalarized multiply-add sequences, and that lane forms are implemented as vector broadcast transformations.
- Risks: Lane index testing is fixed to `1`; invalid indices and other lane numbers are not exercised. The test is Arm-only, not AArch64.
- Study notes: The lane forms are especially informative because they show how a byte vector lane selection is represented by first viewing the source as `i32` chunks.

## `sources/llvm-project/clang/test/CodeGen/arm-neon-endianness.c`
- Purpose: Verifies that `vget_lane`/`vgetq_lane` lane numbering is mapped correctly in IR for little-endian vs big-endian Arm targets.
- Important symbols/config: Separate `LE` and `BE` check prefixes; functions cover `int32x4_t`, `int32x2_t`, and `int64x2_t` lane extraction.
- Dependencies: `<arm_neon.h>`; plain LLVM `extractelement`; target triples differ only by endianness (`armv8a...` vs `armebv8a...`).
- Integration role: Captures ABI-visible lane-index semantics, which matter for source-level intrinsic correctness independent of backend instruction selection.
- Risks: Coverage is narrow and focused on lane extraction only. The `int64x2_t` cases show no endian-dependent remap, so maintainers must not overgeneralize from 32-bit lanes.
- Study notes: The key observation is that 32-bit lane numbering flips within 64-bit chunks on BE in these tests, while 64-bit lane extraction stays stable.

## `sources/llvm-project/clang/test/CodeGen/arm-neon-fma.c`
- Purpose: Checks that NEON fused multiply-add intrinsics lower to `llvm.fma` with the correct operand order and scalar broadcast behavior.
- Important symbols/config: `test_fma_order`, `test_fmaq_order`, `test_vfma_n_f32`, `test_vfmaq_n_f32`; target is Thumbv7 hard-float on Cortex-A7.
- Dependencies: `<arm_neon.h>`; `llvm.fma.v2f32` and `llvm.fma.v4f32`; scalar `n` variants build splat vectors with repeated `insertelement`.
- Integration role: Guards the semantic contract that `vfma(accum, lhs, rhs)` maps to `fma(lhs, rhs, accum)`, not another operand permutation.
- Risks: Exact IR contains many bitcasts due to ABI/legalization shape; cleanup changes may alter checks. Only float32 variants are covered.
- Study notes: Operand-order verification is the central value here; the first two tests are stronger than simple intrinsic-presence checks.

## `sources/llvm-project/clang/test/CodeGen/arm-neon-misc.c`
- Purpose: Regression-style test for `vld1q_lane`/`vst1q_lane` handling with `<2 x i64>` vectors under soft-float ABI.
- Important symbols/config: Comments explicitly state the goal is to avoid poor backend code caused by using i64 types badly for lane ops; functions `t1` and `t2`.
- Dependencies: `<arm_neon.h>`; `llvm.arm.neon.vld1.v2i64.p0`, `llvm.arm.neon.vst1.p0.v1i64`, and shuffles around lane extraction/insertion.
- Integration role: Protects a specific lowering strategy for 64-bit lane loads/stores, likely around backend code quality rather than frontend semantic correctness alone.
- Risks: This file checks only for presence of certain intrinsic calls/shuffles, not the final machine quality mentioned in the comment. It is sensitive to how lane ops are decomposed.
- Study notes: Unlike most files here, this one is explicitly motivated by backend codegen quality, not just semantic intrinsic mapping.

## `sources/llvm-project/clang/test/CodeGen/arm-neon-numeric-maxmin.c`
- Purpose: Tests NEON numeric max/min intrinsics that differ from IEEE NaN-propagating max/min behavior.
- Important symbols/config: `test_vmaxnm_f32`, `test_vmaxnmq_f32`, `test_vminnm_f32`, `test_vminnmq_f32`; autogenerated signature-aware checks.
- Dependencies: `<arm_neon.h>`; Arm-specific LLVM intrinsics `llvm.arm.neon.vmaxnm.*` and `llvm.arm.neon.vminnm.*`.
- Integration role: Ensures frontend uses dedicated numeric max/min intrinsics instead of generic compare/select or ordinary FP max/min intrinsics with different NaN semantics.
- Risks: Only float32 2-lane and 4-lane forms are visible. The semantic distinction is important, but the test verifies mapping, not NaN behavior directly.
- Study notes: These tests are good reference points when distinguishing NEON “numeric” min/max from standard floating max/min lowering.

## `sources/llvm-project/clang/test/CodeGen/arm-neon-shifts.c`
- Purpose: Verifies immediate shift-right and shift-right-accumulate intrinsics, especially edge cases at the maximum shift amount.
- Important symbols/config: `test_shift_vshr`, `test_shift_vshr_smax`, `test_shift_vshr_umax`, `test_shift_vsra`, `test_shift_vsra_smax`, `test_shift_vsra_umax`.
- Dependencies: `<arm_neon.h>`; plain LLVM `lshr`, `ashr`, and `add`; FileCheck uses splat shift constants and `zeroinitializer`.
- Integration role: Confirms Clang canonicalizes special cases like unsigned shift by element width to zero, and signed shift by width to arithmetic shift by width-minus-one.
- Risks: Coverage is limited to 8-bit vectors and two instruction families. These are semantic edge cases, so regressions in constant-folding or intrinsic range handling would matter.
- Study notes: The tests encode the Arm intrinsic rule that a shift-by-width immediate is legal at the API level but maps to special IR behavior rather than a literal over-wide shift.

## `sources/llvm-project/clang/test/CodeGen/arm-neon-vcadd.c`
- Purpose: Tests complex-add NEON intrinsics with 90-degree and 270-degree rotation for FP16 and FP32 vector sizes.
- Important symbols/config: `vcadd_rot90_*`, `vcaddq_rot90_*`, `vcadd_rot270_*`, `vcaddq_rot270_*`; target requires Armv8.3-A and `+fullfp16`.
- Dependencies: `<arm_neon.h>`; LLVM intrinsics `llvm.arm.neon.vcadd.rot90.*` and `llvm.arm.neon.vcadd.rot270.*`.
- Integration role: Ensures Clang preserves the rotation variant explicitly in IR, which is important for complex arithmetic instructions rather than synthesizing from primitive shuffles/adds.
- Risks: The local `result` variables are unused, so the test relies entirely on the intrinsic call surviving through `sroa`; broader semantic behavior is not checked.
- Study notes: This file is a compact illustration of NEON complex-arithmetic intrinsics being first-class IR operations.

## `sources/llvm-project/clang/test/CodeGen/arm-neon-vcvtX.c`
- Purpose: Covers NEON directed float-to-int conversion intrinsics for all four rounding modes shown here: away, nearest, plus-infinity, minus-infinity.
- Important symbols/config: `vcvta*`, `vcvtn*`, `vcvtp*`, `vcvtm*` for signed and unsigned, 2-lane and 4-lane float32 inputs.
- Dependencies: `<arm_neon.h>`; LLVM intrinsics `llvm.arm.neon.vcvtas`, `vcvtau`, `vcvtns`, `vcvtnu`, `vcvtps`, `vcvtpu`, `vcvtms`, `vcvtmu`.
- Integration role: Verifies each source intrinsic maps to a distinct backend-facing conversion intrinsic, preventing accidental collapse to generic `fptosi/fptoui` semantics.
- Risks: Only float32 source vectors are present; scalar, float64, or FP16 conversion families are out of scope here.
- Study notes: This file pairs naturally with the rounding files: there the output stayed floating-point, here the directed rounding mode is embedded in float-to-int conversion intrinsic selection.

## `sources/llvm-project/clang/test/CodeGen/arm-neon-vget.c`
- Purpose: Checks that `vget_low` and `vget_high` intrinsics compile to single `shufflevector` operations without unnecessary bitcasts.
- Important symbols/config: Broad type coverage across signed/unsigned integers, polynomial types, and `float32x4_t`; comment explicitly states the no-bitcast goal.
- Dependencies: `<arm_neon.h>`; LLVM `shufflevector` only.
- Integration role: Protects a clean IR shape for half-vector extraction, which matters for optimization quality and readability of generated IR.
- Risks: The test validates structure rather than final machine code. It covers extraction only, not reinsertion or concatenation operations.
- Study notes: This is one of the cleanest files in the set: the expected lowering is purely lane slicing, and the checks document the exact shuffle masks for low vs high halves.
