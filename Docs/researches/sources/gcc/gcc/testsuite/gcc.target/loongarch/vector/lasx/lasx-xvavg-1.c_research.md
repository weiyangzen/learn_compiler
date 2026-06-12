# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvavg-1.c

## Purpose
This file validates signed LASX vector average operations without rounding. It covers `xvavg` across byte, halfword, word, and doubleword element widths to confirm that GCC maps each intrinsic to the correct signed averaging behavior.

## Important APIs/data structures
- `__m256i` is the working vector type for all checked values.
- The tested intrinsic set is `__lasx_xvavg_b`, `__lasx_xvavg_h`, `__lasx_xvavg_w`, and `__lasx_xvavg_d`.
- `ASSERTEQ_64(__LINE__, expected, actual)` verifies each computed vector.
- Packed 64-bit stores are used to build operand patterns that exercise zero values, negatives, positives, sign-boundary cases, and asymmetric inputs.

## Control flow
- `main` is a long straight-line battery of cases with no helper abstraction.
- The file is grouped by element width: byte tests first, then halfword, then word, then doubleword.
- Within each width group, every case follows the same pattern of operand initialization, expected-result initialization, intrinsic call, and assertion.
- The structure is intentionally repetitive so each failure maps directly to one source line and one intrinsic invocation.

## Dependencies
- `lasxintrin.h` supplies the LASX types and signed average intrinsics.
- `../simd_correctness_check.h` supplies the equality macro used to signal failures.
- The file relies on the DejaGNU header options for LASX enablement and aliasing tolerance.

## Integration points
- This is a target execution test in the GCC LoongArch LASX testsuite.
- It pairs naturally with `lasx-xvavg-2.c`, which exercises the unsigned family, and with the `xvavgr` files, which test rounded averaging.
- The grouped width coverage makes it useful for validating multiple backend patterns from one execution unit.

## Risks
- Signed average semantics around negative odd sums can be subtle; the file’s hard-coded expectations encode the intended truncation behavior, but the source does not document that policy explicitly.
- The file is large and repetitive, so maintenance errors in expected constants are plausible.
- Because only hand-picked vectors are used, there is still room for untested edge conditions even though the width coverage is broad.

## Test/build signals
- Compilation success requires LASX intrinsic support for all signed `xvavg_*` forms in the file.
- Runtime success shows that signed non-rounded average behavior is correct at four lane widths.
- The width progression is the key signal: this is not a single-op smoke test but a family-level regression check.

