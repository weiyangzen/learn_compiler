# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvsub.c

## Purpose
This file is a runtime correctness test for ordinary, non-saturating LASX vector subtraction across byte, halfword, word, doubleword, and quadword forms. It verifies wraparound subtraction semantics and confirms that GCC exposes and lowers the base `xvsub*` intrinsic family correctly.

## Important APIs/Data Structures
- `__lasx_xvsub_b`, `__lasx_xvsub_h`, `__lasx_xvsub_w`, `__lasx_xvsub_d`, `__lasx_xvsub_q`: the full subtraction family covered here.
- `__m256i`: primary vector data type for all comparisons.
- `ASSERTEQ_64`: runtime checker from the shared SIMD harness.
- Handwritten literal initializers stored through `unsigned long *`, used to control lane contents exactly.

## Control Flow
`main()` is a single straight-line regression script with 38 assertions. The intrinsic groups are laid out by width:
- 9 byte-subtract cases
- 8 halfword-subtract cases
- 6 word-subtract cases
- 12 doubleword-subtract cases
- 3 quadword-subtract cases

Each case sets up operands and expected output, calls one `xvsub*` intrinsic, then checks equality. The examples intentionally include wraparound scenarios such as subtracting all-ones, subtracting from zero, and mixing high-bit-set patterns with normal values to expose two’s-complement behavior rather than saturation.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- GCC `dg-options` with LASX enabled

## Integration Points
- Sits alongside `lasx-xvsubi.c`, which tests the immediate unsigned subtract family, and `lasx-xvssub-*`, which test saturating subtract variants.
- Provides a backend semantic baseline for plain subtraction before saturation or immediate-encoding concerns are layered on.
- Uses the same testsuite harness conventions as the rest of the LASX directory, so regressions are easy to compare across arithmetic families.

## Risks
- The test is semantic only; it does not force a particular assembly sequence.
- `q` coverage is comparatively light at three cases, so quadword-specific corner cases may be underrepresented.
- The aliasing-based setup style is intentional for tests but fragile outside this environment.

## Test/Build Signals
- Build signal: successful compilation with `-mlasx -w -fno-strict-aliasing`.
- Runtime signal: all 38 `ASSERTEQ_64` checks must pass.
- Coverage signal: this is the only file in the subset that exercises `__lasx_xvsub_q`, so it is the sole quadword subtraction regression anchor here.
