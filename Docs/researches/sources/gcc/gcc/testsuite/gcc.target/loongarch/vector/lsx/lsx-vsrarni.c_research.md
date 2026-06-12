# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vsrarni.c

## Purpose
This testcase validates immediate-count rounded arithmetic right shift with narrowing and insertion. It covers `__lsx_vsrarni_b_h`, `__lsx_vsrarni_h_w`, `__lsx_vsrarni_w_d`, and `__lsx_vsrarni_d_q`, verifying that rounded shifted values derived from `op0` are narrowed and inserted into a result that also retains content from `op1`.

## Important APIs/data structures
- `__m128i`: source, merge, output, and expected mixed-result vectors.
- `__lsx_vsrarni_b_h`, `__lsx_vsrarni_h_w`, `__lsx_vsrarni_w_d`, `__lsx_vsrarni_d_q`: immediate rounded shift-right narrow-insert intrinsics.
- `ASSERTEQ_64(__LINE__, expected, actual)`: harness validator.
- The intrinsic mix includes the widest `d_q` form, so this file spans all lane-width transitions available in this family.

## Control flow
`main` is linear and data-driven. Every testcase sets `op0`, `op1`, and `result`, calls one `vsrarni*` intrinsic with an immediate count, then checks equality. The expected results demonstrate the insert semantics clearly: some lanes reflect rounded/narrowed data from `op0`, while other lanes preserve portions of `op1`. Large immediate values are included to probe encoding and high-shift behavior in addition to merge placement.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- GCC testsuite options `-mlsx -w -fno-strict-aliasing`

## Integration points
This file is one of the richest integration points in the subset because it combines rounding, arithmetic shift, narrowing, insertion, and immediate encoding. It complements `vsrani.c` by adding rounding and complements `vsrarn.c` by adding insertion/merge behavior. Any GCC backend logic that mishandles operand roles or destination lane placement is likely to surface here.

## Risks
- The result composition is nontrivial: output correctness depends on both transformed `op0` lanes and preserved `op1` lanes.
- Naming is easy to confuse with `vsrar`, `vsrarn`, and `vsrani`, so edits require care.
- Expected values are dense and hand-authored, which raises maintenance cost.
- Without comments, failures may require consulting LSX ISA semantics to determine whether the issue is rounding, narrowing, insertion, or immediate interpretation.

## Test/build signals
- Positive signal: build success indicates the full `vsrarni*` intrinsic family is available.
- Positive signal: runtime success demonstrates correct composition of rounded shift, narrowing, and insertion semantics.
- Negative signal: assertion failures are high-value regression markers because they usually imply a compound semantic bug rather than a trivial constant mismatch.
- Coverage signal: this file is broad, with the largest line count in the subset, indicating it acts as a deep regression net for this family.
