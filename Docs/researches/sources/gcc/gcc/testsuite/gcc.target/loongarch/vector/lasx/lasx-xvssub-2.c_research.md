# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvssub-2.c

## Purpose
This file is the runtime correctness test for unsigned LASX saturating subtraction. It checks that subtraction clamps at zero for unsigned byte, halfword, word, and doubleword lanes instead of wrapping, and that GCC lowers the unsigned intrinsic variants correctly.

## Important APIs/Data Structures
- `__lasx_xvssub_bu`, `__lasx_xvssub_hu`, `__lasx_xvssub_wu`, `__lasx_xvssub_du`: unsigned saturating subtract intrinsics.
- `__m256i`: the vector representation used throughout.
- `ASSERTEQ_64`: 64-bit-chunk vector comparison macro from the shared SIMD harness.
- Literal lane patterns encoded via `unsigned long` stores, which let the test build exact binary inputs without helper constructors.

## Control Flow
Like other runtime LASX intrinsic tests, `main()` is a linear sequence of case blocks. Each block initializes `op0`, `op1`, and `result`, calls one intrinsic, then validates with `ASSERTEQ_64`. There are 45 assertions total:
- 10 byte-unsigned cases
- 11 halfword-unsigned cases
- 11 word-unsigned cases
- 13 doubleword-unsigned cases

The grouping by width is visible directly in call ordering. The examples emphasize zero-clamping behavior, equal-operand cases, mixed-lane values, and wide inputs where only selected lanes underflow.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- GCC testsuite driver options `-mlasx -w -fno-strict-aliasing`

## Integration Points
- Completes the signed/unsigned split with `lasx-xvssub-1.c`.
- Runs in the LoongArch LASX target testsuite as a backend semantic regression test.
- Shares the same harness, input-construction idiom, and reporting style as neighboring LASX files, making it easy to compare failures across the saturating arithmetic family.

## Risks
- Example-driven coverage means the file is good at catching known regressions but not exhaustive across all unsigned boundary combinations.
- The aliasing-heavy initialization style depends on the testsuite’s permissive compile flags.
- No assembly scan is present, so the file does not guarantee a specific mnemonic sequence as long as runtime semantics remain correct.

## Test/Build Signals
- Build signal: successful compilation under `-mlasx`.
- Runtime signal: all 45 `ASSERTEQ_64` checks must pass.
- Coverage signal: this file has broader case volume than the signed companion, especially at `du` width, suggesting special attention to unsigned underflow behavior in the backend.
