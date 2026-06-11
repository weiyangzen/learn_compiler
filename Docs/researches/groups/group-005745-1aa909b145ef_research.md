## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vmldav.c`
- Purpose: CodeGen coverage for MVE multiply-accumulate reduction intrinsics that lower to `llvm.arm.mve.vmldava*`, including accumulate/subtract, exchange (`x`), explicit accumulator vs implicit zero accumulator, and predicated forms.
- Important symbols/config: `vmladavaq_*`, `vmladavaxq_*`, `vmlsdavaq_*`, `vmlsdavaxq_*`, plus shorter `vmladav*`/`vmlsdav*` forms. `POLYMORPHIC` switches between overloaded and suffixed APIs. `RUN` lines use `+mve.fp`, `mem2reg,sroa`, and `FileCheck`.
- Dependencies: `<arm_mve.h>`, Arm/AArch64 registered backends, MVE FP-capable target triple.
- Integration role: Verifies Clang’s builtin selection and LLVM intrinsic flag encoding. The first intrinsic operands act as mode bits for signedness, subtract-vs-add, and exchange behavior; predicated variants also verify `mve_pred16_t` lowering through `llvm.arm.mve.pred.i2v.*`.
- Risks: This file is mostly mechanically generated and highly repetitive, so copy/paste drift is the main failure mode; correctness depends on the small integer mode flags in each `CHECK` line more than on the C bodies themselves.
- Study notes: Distinguish the two API families: `...ava...` takes an explicit scalar accumulator; `...av...` starts from zero. Predicated forms widen the lane mask differently per element width (`v16i1`, `v8i1`, `v4i1`).

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vmlldav.c`
- Purpose: Tests long multiply-accumulate reduction intrinsics that return 64-bit accumulators, including rounded variants (`vrml*`), signed/unsigned modes, exchange variants, and predicated forms.
- Important symbols/config: `vmlaldava*`, `vmlsldava*`, `vrmlaldavha*`, `vrmlsldavha*`, plus zero-accumulator `vmlaldav*` / `vrmlaldavh*`. Checks target `llvm.arm.mve.vmlldava*` and `llvm.arm.mve.vrmlldavha*`.
- Dependencies: `<arm_mve.h>`, `+mve.fp`, Arm/AArch64 target registration, `mem2reg,sroa`.
- Integration role: Validates ABI-sensitive lowering of 64-bit accumulators into `{ i32, i32 }` intrinsic returns, including split/join logic with `lshr`, `trunc`, `extractvalue`, `shl`, and `or`.
- Risks: This file is especially sensitive to calling convention details because the source-level `int64_t/uint64_t` accumulator is split into low/high 32-bit pieces. Visible naming inconsistencies such as `test_vmlsldaxvaq_s16`, `test_vmlsldavxvq_s16`, and corresponding `_p_` forms look like test-function typos even though the checked intrinsic lowering is coherent.
- Study notes: The key pattern is “C intrinsic with 64-bit accumulator” => “LLVM intrinsic returning `{i32,i32}`”. Predicated forms add mask materialization before the same pack/unpack sequence.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vmovl.c`
- Purpose: Verifies widening move intrinsics that select bottom/top lanes and sign- or zero-extend them, with normal, masked-merge (`_m`), and masked-undef (`_x`) forms.
- Important symbols/config: `vmovlbq_*`, `vmovltq_*`; predicated lowering goes through `llvm.arm.mve.vmovl.predicated.*` with two integer mode flags: signedness and bottom/top selection.
- Dependencies: `<arm_mve.h>`, `+mve` only, not `+mve.fp`; `mem2reg`.
- Integration role: Checks that unpredicated forms are optimized into pure LLVM vector IR (`shufflevector` + `sext`/`zext`) rather than MVE-specific intrinsics, while predicated forms remain explicit MVE intrinsics.
- Risks: Mask semantics differ between `_m` and `_x` forms by inactive value (`inactive` vs `undef`), so subtle regressions could still pass if only lane selection is inspected.
- Study notes: Bottom forms pick even-indexed lanes; top forms pick odd-indexed lanes. Predication width follows the widened result length, not the original source lane count.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vmovn.c`
- Purpose: Tests narrowing move intrinsics that merge widened vectors back into lower-width vectors, with special coverage for little-endian vs big-endian lowering.
- Important symbols/config: `vmovnbq_*`, `vmovntq_*`, masked `_m` forms. `LE` and `BE` check prefixes compare plain `bitcast` lowering on little-endian with `llvm.arm.mve.vreinterpretq.*` on big-endian.
- Dependencies: `<arm_mve.h>`, `+mve`, both `thumbv8.1m.main` and `thumbebv8.1m.main-arm` triples.
- Integration role: Confirms endian-aware vector reinterpretation plus lane interleaving, and checks predicated narrowing via `llvm.arm.mve.vmovn.predicated.*`.
- Risks: Endianness handling is the main sharp edge; this file exists to catch exactly that. Because BE and LE use different intermediate IR, refactors around bitcasts/reinterprets could regress only one side.
- Study notes: `nb` inserts into the bottom half, `nt` into the top half. Unpredicated forms are mostly expressed as shuffle/trunc logic; predicated forms route through dedicated intrinsics.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vmulhq.c`
- Purpose: Covers high-half integer multiply intrinsics and their predicated forms.
- Important symbols/config: Unpredicated `vmulhq_u8`, `vmulhq_s16`, `vmulhq_u32`; predicated merge `_m_*` and undef `_x_*` lower to `llvm.arm.mve.mulh.predicated.*`; unpredicated forms use `llvm.arm.mve.vmulh.*`.
- Dependencies: `<arm_mve.h>`, `+mve.fp`, `mem2reg`.
- Integration role: Verifies the signedness flag passed to the high-half multiply intrinsic and mask lowering through `pred.i2v`.
- Risks: Coverage is visibly selective rather than exhaustive, so missing type combinations would need neighboring tests to catch regressions. The signedness bit is easy to mis-set because the intrinsic name stays the same while the final `i32` mode changes.
- Study notes: `_m` preserves inactive lanes from an explicit vector; `_x` leaves them `undef`. That distinction is consistent across the MVE test set.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vmullbq.c`
- Purpose: Tests widening multiply of bottom lanes for integer and polynomial element types, including merge and undef predicated forms.
- Important symbols/config: `vmullbq_int_*`, `vmullbq_poly_*`; checks `llvm.arm.mve.vmull.*` or `llvm.arm.mve.vmull.poly.*` unpredicated and `llvm.arm.mve.mull.*.predicated.*` for masked forms. The last integer mode controls signedness; the second mode distinguishes bottom half.
- Dependencies: `<arm_mve.h>`, `+mve.fp`, `mem2reg`.
- Integration role: Ensures Clang chooses the correct widening-multiply intrinsic family and encodes polynomial vs integer semantics distinctly.
- Risks: Polynomial and integer variants are easy to conflate because the source signatures are structurally similar. Predicated width shrinks with widened result lanes (`v8i1`, `v4i1`, `v2i1`), so mask-width mismatches are another likely bug class.
- Study notes: “`b`” means lower/even half selection before widening. Polynomial multiply uses a different intrinsic namespace from integer multiply.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vmulltq.c`
- Purpose: Twin of `vmullbq.c`, but for top-half widening multiply and polynomial top-half multiply.
- Important symbols/config: `vmulltq_int_*`, `vmulltq_poly_*`; unpredicated checks use `llvm.arm.mve.vmull.*(..., i32 ..., i32 1)` or `vmull.poly(..., i32 1)` to encode top-lane selection.
- Dependencies: `<arm_mve.h>`, `+mve.fp`, `mem2reg`.
- Integration role: Verifies that Clang flips the lane-selection mode bit for top-half operations while preserving the same signedness/polynomial lowering rules as bottom-half tests.
- Risks: Since this file differs from `vmullbq.c` mostly by a single selector bit, it is vulnerable to accidental duplication errors; the visible value `i32 1` in checks is the core assertion.
- Study notes: Read this together with `vmullbq.c`; the delta is mainly “bottom vs top” lane selection.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vmulq.c`
- Purpose: Broad coverage for plain vector multiply, including integer/floating variants, predication, scalar splats, and strict-vs-nonstrict FP behavior.
- Important symbols/config: `vmulq_*`, `vmulq_m_*`, `vmulq_x_*`, scalar `vmulq_n_*`, and predicated scalar forms. `CHECK-NONSTRICT` expects plain `fmul`; `CHECK-STRICT` expects `llvm.arm.mve.vmul` / `llvm.arm.mve.mul.predicated` with strict FP attributes.
- Dependencies: `<arm_mve.h>`, `+mve.fp`, `-frounding-math -fexperimental-strict-floating-point` for strict branches, `sroa`.
- Integration role: Confirms that integer multiply lowers to ordinary LLVM `mul`, FP multiply can stay as `fmul` in relaxed mode, and strict FP forces target intrinsics with constrained semantics.
- Risks: This file mixes many dimensions: scalar splatting, predication, integer vs FP, and strictness. The last few `*_m_f32` / `*_x_f32` tests are especially important because FP predicated lowering is easier to mishandle than integer cases.
- Study notes: Scalar forms are implemented by explicit splat construction in IR before the same multiply path. Strict FP changes the lowering strategy, not the source API.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vornq.c`
- Purpose: Tests bitwise OR-NOT intrinsics across integer and bitwise-on-float forms, including masked/undef predication.
- Important symbols/config: `vornq_*`, `vornq_m_*`, `vornq_x_*`; unpredicated lowering is `xor` with all-ones then `or`, while predicated forms call `llvm.arm.mve.orn.predicated.*`.
- Dependencies: `<arm_mve.h>`, `+mve.fp`, `mem2reg`.
- Integration role: Verifies that float forms are treated as bitwise operations via `bitcast` to integer vectors rather than numeric FP ops.
- Risks: Visible anomaly: the final function is named `test_vornq_m_f32` but the body calls `vornq_x` / `vornq_x_f32`, and the check uses `undef` inactive semantics, so the test name and implementation disagree. That looks like a generated test bug or misnamed function.
- Study notes: Float variants are pure bit-pattern transforms. For predicated forms, compare the inactive operand: integer `_m` uses `inactive`, `_x` uses `undef`; the suspicious final FP case follows `_x` semantics despite the `_m_` name.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vorrq.c`
- Purpose: Tests bitwise OR intrinsics on integer and bitwise-float vectors, plus masked/undef forms.
- Important symbols/config: `vorrq_*`, `vorrq_m_*`, `vorrq_x_*`; integer unpredicated cases lower to plain `or`, float forms use `bitcast` to `i32` vectors then `or`.
- Dependencies: `<arm_mve.h>`, `+mve.fp`, `mem2reg`.
- Integration role: Checks that normal OR is not forced through target intrinsics when generic LLVM IR suffices, but predicated forms use `llvm.arm.mve.orr.predicated.*`.
- Risks: Same visible anomaly pattern as `vornq.c`: the last function is named `test_vorrq_m_f32`, but the body calls `vorrq_x` / `vorrq_x_f32`, and the check uses `undef`. That mismatch should be treated as a likely test-generation defect.
- Study notes: The float coverage here is really “bitwise OR on float storage,” not arithmetic FP behavior.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vqaddq.c`
- Purpose: Covers saturating add intrinsics for vectors and scalar-splat variants, with masked forms.
- Important symbols/config: `vqaddq_*`, `vqaddq_m_*`, `vqaddq_n_*`, `vqaddq_m_n_*`; unpredicated lowering uses generic LLVM saturation intrinsics `llvm.uadd.sat.*` / `llvm.sadd.sat.*`, while predicated forms use `llvm.arm.mve.qadd.predicated.*` with a signedness flag.
- Dependencies: `<arm_mve.h>`, `+mve.fp`, `mem2reg`.
- Integration role: Verifies that Clang prefers target-independent saturation intrinsics for unconditional code but uses MVE-specific predicated intrinsics when masking is required.
- Risks: Mixed use of generic LLVM and target-specific intrinsics means backend changes on either side can affect this test. Scalar-splat forms depend on correct broadcast construction before saturation.
- Study notes: Signedness is encoded both in the generic intrinsic name (`sadd` vs `uadd`) and, for predicated forms, an extra integer mode bit.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vqdmlad.c`
- Purpose: Large matrix of saturating doubled multiply-add/subtract helpers with optional rounding and exchange behavior, plus predicated forms.
- Important symbols/config: `vqdmladh*`, `vqdmlsdh*`, `vqrdmladh*`, `vqrdmlsdh*` and `...xq...` variants. All lower to `llvm.arm.mve.vqdmlad*` with three mode bits encoding exchange, rounding, and subtract behavior.
- Dependencies: `<arm_mve.h>`, `+mve.fp`, `mem2reg`.
- Integration role: Ensures the overloaded Arm C intrinsic surface maps onto one underlying LLVM intrinsic family with flag-based behavior selection, and that predicated forms lower to `llvm.arm.mve.vqdmlad.predicated.*`.
- Risks: This file is very repetitive and the behavioral differences are almost entirely encoded in tiny integer flags, so it is susceptible to silent copy/paste mistakes. The tests are valuable precisely because the C surface names diverge while the backend intrinsic stays unified.
- Study notes: Read the suffixes compositionally: `q` vector form, `r` adds rounding, `sd` vs `ad` selects subtract/add flavor, `x` selects exchanged lanes, `_m` adds explicit predicate+inactive merge.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vqdmulhq.c`
- Purpose: Tests saturating doubled multiply-high intrinsics, including scalar splats and masked forms.
- Important symbols/config: `vqdmulhq_*`, `vqdmulhq_m_*`, `vqdmulhq_n_*`, `vqdmulhq_m_n_*`; unpredicated lowering uses `llvm.arm.mve.vqdmulh.*`, predicated uses `llvm.arm.mve.qdmulh.predicated.*`.
- Dependencies: `<arm_mve.h>`, `+mve.fp`, `mem2reg`.
- Integration role: Validates both direct vector-vector lowering and vector-scalar broadcast lowering for a saturating, signed-only arithmetic operation.
- Risks: Because only signed variants exist here, accidental unsigned support or wrong intrinsic selection would be a semantic bug. Scalar forms again depend on explicit splat generation.
- Study notes: This is the high-half counterpart to widening doubled multiply tests; unlike plain `vmulq`, these always stay in MVE-specific intrinsic space.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vqdmullbq.c`
- Purpose: Verifies saturating doubled widening multiply for bottom lanes, with vector-vector, scalar-splat, and masked forms.
- Important symbols/config: `vqdmullbq_*`, `vqdmullbq_m_*`, `vqdmullbq_n_*`, `vqdmullbq_m_n_*`; checks `llvm.arm.mve.vqdmull.*(..., i32 0)` for bottom-half selection and predicated `llvm.arm.mve.vqdmull.predicated.*`.
- Dependencies: `<arm_mve.h>`, `+mve.fp`, `mem2reg`.
- Integration role: Confirms correct lowering to widened result types (`v4i32`, `v2i64`) and correct predicate width adaptation.
- Risks: The main risk is confusing bottom/top selector bits with the sibling `vqdmulltq` tests; all meaningful behavior differences collapse to that final selector argument.
- Study notes: Compare with `vqdmulltq.c`; this file is the bottom-half (`i32 0`) variant.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vqdmulltq.c`
- Purpose: Top-half companion to `vqdmullbq.c` for saturating doubled widening multiply.
- Important symbols/config: `vqdmulltq_*`, `_m_*`, `_n_*`, `_m_n_*`; unpredicated checks use `llvm.arm.mve.vqdmull.*(..., i32 1)` to indicate top-half lane selection.
- Dependencies: `<arm_mve.h>`, `+mve.fp`, `mem2reg`.
- Integration role: Ensures the top-half selector is preserved through vector-vector, scalar, and predicated lowering paths.
- Risks: Minimal structural variation from the bottom-half file makes this a classic duplication-sensitive test; the selector value is the essential assertion.
- Study notes: This pair of files is useful for understanding how MVE encodes half-lane selection in widening arithmetic intrinsics.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vqmovn.c`
- Purpose: Tests saturating narrowing moves, including signed-to-signed, unsigned-to-unsigned, and signed-to-unsigned (`vqmovun*`) forms, for both bottom/top insertion and predication.
- Important symbols/config: `vqmovnbq_*`, `vqmovntq_*`, `vqmovunbq_*`, `vqmovuntq_*`, plus `_m` forms. All lower to `llvm.arm.mve.vqmovn*` with three mode bits that encode destination signedness, source signedness, and bottom/top placement.
- Dependencies: `<arm_mve.h>`, `+mve`, `mem2reg`.
- Integration role: Validates that several distinct C APIs are normalized onto a single intrinsic family with flag-based mode selection, including masked narrowing via `llvm.arm.mve.vqmovn.predicated.*`.
- Risks: This file is dense with mode-bit combinations; signed-to-unsigned cases are especially easy to misread because they differ from unsigned-to-unsigned by only one flag. Since everything shares the same intrinsic name, the checks rely heavily on those flags.
- Study notes: The visible three-flag scheme is the main takeaway: destination signedness, source signedness, and low/top placement are all encoded numerically rather than by separate intrinsic names.
