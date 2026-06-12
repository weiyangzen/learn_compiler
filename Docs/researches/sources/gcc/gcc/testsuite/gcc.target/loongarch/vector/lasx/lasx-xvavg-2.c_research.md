# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvavg-2.c

## Purpose
This file tests the unsigned LASX vector average family without rounding. It verifies that GCC handles unsigned averaging rules across byte, halfword, word, and doubleword widths using `xvavg_*u` intrinsics.

## Important APIs/data structures
- `__m256i` is used for all active vectors.
- The covered intrinsics are `__lasx_xvavg_bu`, `__lasx_xvavg_hu`, `__lasx_xvavg_wu`, and `__lasx_xvavg_du`.
- `ASSERTEQ_64(__LINE__, expected, actual)` is the uniform check point after each call.
- The constant patterns include all-zero, all-ones, maximum unsigned lane values, and mixed sparse values chosen to expose unsigned-halfway behavior.

## Control flow
- `main` is a flat sequence of independent cases grouped by lane width.
- Each group seeds vectors, calls the corresponding unsigned average intrinsic, and compares the observed vector against a precomputed expected value.
- There is no branching logic; the file is effectively a data-driven execution script encoded directly in C assignments.

## Dependencies
- `lasxintrin.h` provides the unsigned average intrinsics and vector types.
- `../simd_correctness_check.h` provides the assertion macro.
- The `dg-options` line is required to compile the LASX code and to support the pointer-cast initialization style.

## Integration points
- This file complements `lasx-xvavg-1.c` by testing the unsigned interpretation of the same conceptual operation family.
- It also pairs with `lasx-xvavgr-2.c`, which exercises the rounded unsigned average forms.
- Its only runtime integration is the GCC testsuite execution harness.

## Risks
- Unsigned-average behavior differs materially from signed-average behavior on high-bit-set lanes, so mixing the two during maintenance would silently invalidate expected data.
- The expected constants are compact but opaque; they are efficient for regression testing and less efficient for human review.
- As with sibling LASX tests, pointer-based vector initialization assumes the compile flags in the file header remain intact.

## Test/build signals
- Passing compilation confirms availability of the unsigned LASX average intrinsic set.
- Passing execution confirms correct unsigned averaging across four width classes, including values near unsigned maxima.
- The file provides a strong signal for signedness regressions because it mirrors the signed test structure while changing only the intrinsic family and expectations.

