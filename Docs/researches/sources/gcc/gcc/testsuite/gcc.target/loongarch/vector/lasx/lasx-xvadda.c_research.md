# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvadda.c

## Purpose
This file validates the LASX absolute-add intrinsics, `__lasx_xvadda_*`, across byte, halfword, word, and doubleword element widths. The expected outputs indicate that operands are combined after absolute-value treatment rather than simple modular addition, so the test is aimed at backend correctness for a more specialized arithmetic family than `xvadd`.

## Important APIs and Data Structures
- `__lasx_xvadda_b`, `__lasx_xvadda_h`, `__lasx_xvadda_w`, `__lasx_xvadda_d`: the four LASX intrinsics under test.
- `ASSERTEQ_64(__LINE__, expected, actual)`: oracle macro used after each intrinsic invocation.
- `__m256i`: the only vector type actually exercised in the test logic.
- 64-bit lane stores through `unsigned long *`: used to build exact bit patterns for inputs and expected results.
- DG options at line 1: `-mlasx` enables the target ISA and `-fno-strict-aliasing` protects the punning pattern.

## Control Flow
`main` is a straight-line battery of cases from line 30 through line 781. Each case follows the same five-step flow: assign `op0`, assign `op1`, assign `result`, call the selected `__lasx_xvadda_*` intrinsic, then compare with `ASSERTEQ_64`. The intrinsic coverage is interleaved rather than strictly block-separated, but the line inventory shows heavy repetition of all four width variants:
- `__lasx_xvadda_b` appears at lines such as 105, 150, 270, 360, 405, 570, 675, and 750.
- `__lasx_xvadda_h` appears throughout the file at many checkpoints including 135, 195, 240, 300, 420, 495, 615, 660, and 720.
- `__lasx_xvadda_w` is also frequent, including lines 30, 60, 180, 225, 390, 525, 600, 645, 690, and 735.
- `__lasx_xvadda_d` appears in another repeated stream including lines 45, 75, 90, 120, 165, 255, 450, 585, 705, 765, and 780.

The case set mixes zeros, all-ones, sign-heavy negative patterns, and heterogeneous payloads to check how absolute-value handling interacts with per-lane widening and carry behavior.

## Dependencies
- `../simd_correctness_check.h` for equality checking and failure reporting.
- `<lasxintrin.h>` for LASX intrinsic/type declarations.
- GCC’s LoongArch LASX runtime test harness, which compiles and executes the binary under DejaGnu.

## Integration Points
The file sits in the LoongArch LASX target testsuite and depends on the compiler front end, intrinsic headers, and backend instruction lowering all agreeing on `xvadda` semantics. Because it mixes all four widths in one source file, it can catch width-specific backend regressions without needing separate harness plumbing.

## Risks
- The semantic intent of `xvadda` must be inferred from inputs and outputs because the file contains no explanatory comments; maintainers need ISA knowledge to judge whether an expected vector is correct.
- Interleaved intrinsic families make targeted debugging slower than in files that keep one width family per section.
- Repetition raises copy/paste risk in expected vectors, especially for negative-value and all-ones cases.
- The same aliasing caveat applies here as in other LASX tests: safety depends on `-fno-strict-aliasing`.

## Test and Build Signals
- Build signal: compile succeeds only if LASX intrinsics and options are accepted.
- Runtime signal: every `ASSERTEQ_64` call must pass; failures are line-attributed.
- Coverage signal: the file is larger than the plain-add test and contains dense, repeated coverage of `b/h/w/d` absolute-add variants, suggesting regression sensitivity rather than minimal smoke coverage.
