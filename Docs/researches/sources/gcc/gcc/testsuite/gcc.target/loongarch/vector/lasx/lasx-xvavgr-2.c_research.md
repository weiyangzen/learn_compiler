# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvavgr-2.c

## Purpose
This file tests the unsigned rounded-average LASX family. It verifies that GCC emits the correct `xvavgr_*u` operations and that unsigned midpoint rounding behaves correctly for byte, halfword, word, and doubleword lanes.

## Important APIs/data structures
- `__m256i` is used for all checked vector values.
- The covered intrinsics are `__lasx_xvavgr_bu`, `__lasx_xvavgr_hu`, `__lasx_xvavgr_wu`, and `__lasx_xvavgr_du`.
- `ASSERTEQ_64(__LINE__, expected, actual)` performs the pass/fail comparison after each intrinsic invocation.
- The test data includes zero paired with all-ones, matching operands, sparse literals, and high unsigned values that make rounding semantics visible.

## Control flow
- `main` is a straight-line suite of cases grouped by width, starting with bytes and progressing to larger unsigned element sizes.
- Each case explicitly seeds both operands and the expected vector result, calls one intrinsic, then validates it.
- The structure mirrors `lasx-xvavg-2.c`, but expected values differ where rounding should bias midpoint results upward.

## Dependencies
- `lasxintrin.h` provides the LASX unsigned rounded-average intrinsics and vector types.
- `../simd_correctness_check.h` provides the assertion helper.
- The test depends on the `dg-options` header to enable LASX and preserve the aliasing assumptions of the setup code.

## Integration points
- This source belongs to the GCC LoongArch LASX testsuite and is the unsigned rounded counterpart to `lasx-xvavgr-1.c`.
- It integrates at the backend validation layer rather than with any application-facing code.
- Together with the non-rounded unsigned file, it helps distinguish plain-average bugs from rounded-average bugs under unsigned interpretation.

## Risks
- Unsigned rounded average is easy to get subtly wrong at midpoint boundaries, especially near maximum lane values; the file is designed to catch that class of error, but only for representative constants.
- Because the test spans four widths in one source, a backend regression confined to one width can still require careful manual triage after the initial line-number failure.
- The setup style again depends on disabled strict-aliasing assumptions and on the LASX intrinsic ABI matching the hard-coded expectations.

## Test/build signals
- Successful compilation confirms support for the unsigned rounded-average LASX intrinsic family.
- Passing execution indicates correct code generation and runtime behavior for unsigned rounded averages across byte, halfword, word, and doubleword lanes.
- This file is especially valuable as a regression signal for midpoint-rounding behavior under unsigned semantics.

