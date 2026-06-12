# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvavgr-1.c

## Purpose
This file validates signed LASX rounded-average operations. Compared with `xvavg`, the `xvavgr` family adds rounding behavior, so the test is aimed at catching off-by-one errors in signed midpoint handling across all major lane widths.

## Important APIs/data structures
- `__m256i` is the active vector container for inputs, outputs, and expectations.
- The tested intrinsics are `__lasx_xvavgr_b`, `__lasx_xvavgr_h`, `__lasx_xvavgr_w`, and `__lasx_xvavgr_d`.
- `ASSERTEQ_64(__LINE__, expected, actual)` is used for every validation step.
- The literal vectors include zero/nonzero combinations, negative-looking constants, alternating patterns, and values that expose rounding differences from plain truncating average.

## Control flow
- `main` is a long, branch-free sequence of cases grouped by element width.
- Every case fully resets operands and expected output, performs one rounded-average intrinsic call, and asserts equality immediately.
- The organization mirrors `lasx-xvavg-1.c`, but the expected values differ where rounding should change the midpoint result.

## Dependencies
- `lasxintrin.h` provides the signed rounded-average intrinsics and LASX vector types.
- `../simd_correctness_check.h` supplies the assertion macro.
- The file relies on the DejaGNU options line for target enablement and aliasing behavior.

## Integration points
- This source is part of the LoongArch LASX execution-test suite for GCC.
- It complements the non-rounded signed average file and therefore helps isolate whether a regression is in generic averaging or specifically in rounded midpoint handling.
- The width-spanning structure makes it relevant to multiple backend lowering patterns in one test file.

## Risks
- Rounded signed averages are prone to fencepost errors, especially when operands straddle negative and positive ranges; this file detects many such cases but still depends on hand-curated vectors.
- The file is large enough that future edits can accidentally desynchronize expected values across width groups.
- Failures identify the line and packed output mismatch but not the precise lane-level rounding rule that was violated.

## Test/build signals
- Successful compilation shows the compiler accepts all signed `xvavgr_*` LASX forms used here.
- A passing run is strong evidence that signed rounded average semantics are implemented correctly across byte, halfword, word, and doubleword elements.
- Differences between this file and `lasx-xvavg-1.c` are especially useful when diagnosing off-by-one regressions in midpoint calculations.

