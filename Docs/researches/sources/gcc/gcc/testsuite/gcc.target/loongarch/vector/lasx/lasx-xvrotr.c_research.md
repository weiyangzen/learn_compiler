# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvrotr.c

## Purpose
This file is a GCC LASX runtime correctness test for variable-lane rotate-right intrinsics. It verifies that `__lasx_xvrotr_b`, `__lasx_xvrotr_h`, `__lasx_xvrotr_w`, and `__lasx_xvrotr_d` produce the expected per-element bit rotations when the shift amount comes from a second vector operand.

## Important APIs/Data Structures
- `__m256i`, `__m256`, `__m256d`: LASX 256-bit vector types declared for consistency with the testsuite template, although integer vectors drive the actual checks.
- `__lasx_xvrotr_b/h/w/d(...)`: intrinsics under test, covering 8-bit, 16-bit, 32-bit, and 64-bit element widths.
- `ASSERTEQ_64(__LINE__, expected, actual)`: shared harness macro from `../simd_correctness_check.h` that compares the vectors as 64-bit chunks and ties failures to the source line.
- Lane initialization pattern: the test writes raw 64-bit values into `__m256i` storage via `((unsigned long *)&vec[idx])`, then treats the same storage as the input vector.

## Control Flow
`main` is a straight-line sequence of test cases. Each case:
1. Writes literal values into `__m256i_op0`, `__m256i_op1`, and `__m256i_result`.
2. Calls one rotate intrinsic.
3. Checks the returned vector with `ASSERTEQ_64`.

There is no branching beyond whatever the assertion macro does on mismatch. The file intentionally mixes zero inputs, all-ones inputs, patterned inputs, and shift-control vectors containing negative-looking values or large values to exercise the instruction's effective shift masking rules.

## Dependencies
- `../simd_correctness_check.h` for vector comparison and failure reporting.
- `<lasxintrin.h>` for LASX intrinsic declarations and vector types.
- DejaGnu compile directive `-mlasx -w -fno-strict-aliasing`.

The `-fno-strict-aliasing` flag matters because the test relies on type-punning through `unsigned long *` into vector objects.

## Integration Points
This source is meant for GCC's LoongArch LASX testsuite, not for production linkage. Its integration points are:
- GCC's intrinsic lowering for `__lasx_xvrotr_*`.
- The testsuite runtime that builds and executes the binary on LASX-capable hardware or emulator.
- The shared SIMD correctness harness that normalizes comparison behavior across many LASX tests.

## Risks
- The test is tightly coupled to GCC's vector layout assumptions and the lane ordering expected by the harness.
- It validates literal examples rather than a generated oracle, so gaps in case selection can miss backend bugs.
- The aliasing-based initialization pattern is portable only within the intended GCC testsuite environment.
- Because the comparison is chunked at 64 bits, diagnosing a failing sub-lane still requires reading the case data manually.

## Test/Build Signals
- Success signal: all `ASSERTEQ_64` checks pass and `main` returns `0`.
- Failure signal: the harness reports the line number of the mismatching intrinsic call.
- Build signal: compilation requires LASX enabled via `-mlasx`; failure to recognize the intrinsics indicates a frontend or target configuration problem.
