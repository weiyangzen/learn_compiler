# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvsubwev-2.c

## Purpose
This companion runtime test covers the unsigned forms of LASX even-lane widening subtraction. It verifies that the `..._bu`, `..._hu`, `..._wu`, and `..._du` variants widen unsigned inputs correctly before subtracting.

## Important APIs/Data Structures
- Uses `__m256i` as the real carrier for all test vectors.
- Uses `ASSERTEQ_64` from `../simd_correctness_check.h` for result checking.
- Intrinsics under test are the unsigned widening subtract family such as `__lasx_xvsubwev_h_bu` through `__lasx_xvsubwev_q_du`.

## Control Flow
- `main` follows the standard intrinsic-test template: declare vectors, assign literal values into lanes, invoke an intrinsic, and compare against a precomputed result.
- Testcases cover zeros, mixed sign-bit patterns, and values that demonstrate unsigned extension before subtraction.
- Execution ends with `return 0` after all assertions pass.

## Dependencies
- `<lasxintrin.h>` for LASX unsigned widening subtract intrinsics.
- `../simd_correctness_check.h` for the comparison macros.
- LASX-enabled compilation plus `-fno-strict-aliasing`.

## Integration Points
- Executes inside GCC's DejaGnu target suite for LoongArch LASX.
- Complements `lasx-xvsubwev-1.c` by separating unsigned semantics from signed semantics.
- Acts as a regression guard for backend lowering and intrinsic headers at the same time.

## Risks
- The write-by-cast vector initialization style is brittle if the test harness or ABI assumptions change.
- Expected values are embedded as literals, so maintenance mistakes can create false positives or false negatives.
- The file checks representative cases only and does not prove full lane-space coverage.

## Test/Build Signals
- `dg-options "-mlasx -w -fno-strict-aliasing"`.
- Pass condition is successful execution with no assertion failure.
- There are no `scan-assembler` directives; the focus is semantic correctness.
