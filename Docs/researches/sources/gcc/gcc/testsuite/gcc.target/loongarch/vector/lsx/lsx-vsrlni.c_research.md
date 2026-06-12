# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vsrlni.c

## Purpose
This testcase verifies immediate-count logical right shift with narrowing and insertion. It exercises `__lsx_vsrlni_b_h`, `__lsx_vsrlni_h_w`, `__lsx_vsrlni_w_d`, and `__lsx_vsrlni_d_q`, making sure logical zero-fill shifts from `op0` are narrowed and inserted into a result that also preserves lanes from `op1`.

## Important APIs/data structures
- `__m128i`: source vector, merge vector, actual output, and expected mixed output.
- `__lsx_vsrlni_b_h`, `__lsx_vsrlni_h_w`, `__lsx_vsrlni_w_d`, `__lsx_vsrlni_d_q`: immediate logical shift-right narrow-insert intrinsics.
- `ASSERTEQ_64(__LINE__, expected, actual)`: verification macro.
- The expected results encode both transformed lanes and unmodified inserted lanes, which is central to understanding this family.

## Control flow
Like the other files, `main` is a straight-line list of cases. Each block initializes `op0`, `op1`, and expected `result`, calls one `vsrlni*` intrinsic with a constant shift count, and asserts the returned vector. The cases include zero shifts, large shifts, all-ones input patterns that demonstrate zero-fill after shifting, and mixed-source outputs that prove insertion semantics.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- Testsuite options `-mlsx -w -fno-strict-aliasing`

## Integration points
This file combines logical shifting, narrowing, insertion, and immediate encoding. It is the logical counterpart to the signed `vsrani`/`vsrarni` files and the insert counterpart to `vsrln.c`. Backend bugs in operand ordering, lane placement, or zero-fill semantics can all surface here.

## Risks
- Output vectors are composites of two operands, which makes manual verification more complex than in plain shift files.
- The `d_q` form introduces the widest source type in the family, increasing the chance of backend edge cases.
- Immediate counts are central to behavior, but there are no explanatory comments for why particular constants were chosen.
- Dense constant tables can make accidental expectation drift hard to detect during review.

## Test/build signals
- Positive signal: build success indicates the full logical narrow-insert immediate intrinsic family is recognized.
- Positive signal: passing assertions demonstrate correct zero-fill, narrowing, and merge behavior.
- Negative signal: a failed case usually points to a compound semantic regression rather than a simple shift bug.
- Cross-family signal: comparing failures here with `vsrln.c` helps isolate whether the issue is in insertion semantics or in the base logical narrowing operation itself.
