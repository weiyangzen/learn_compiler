# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvsubwod-2.c

## Purpose
This is the unsigned odd-lane widening-subtract validation for LASX. It ensures the compiler and intrinsic headers implement unsigned extension and odd-lane selection correctly for the `xvsubwod` family.

## Important APIs/Data Structures
- `__m256i` vectors hold the source operands and expected outputs.
- `ASSERTEQ_64` from the SIMD correctness harness checks bit-exact results.
- The tested intrinsics are the unsigned odd-lane forms such as `__lasx_xvsubwod_h_bu` through `__lasx_xvsubwod_q_du`.

## Control Flow
- `main` is a straight-line set of cases: initialize inputs, initialize expected output, call one intrinsic, assert equality.
- Testcases intentionally mix zeros, all-ones patterns, and asymmetric operands to expose unsigned-widening behavior.
- The function exits successfully only after every odd-lane case passes.

## Dependencies
- `<lasxintrin.h>`.
- `../simd_correctness_check.h`.
- DejaGnu compile options enabling LASX and disabling strict-aliasing assumptions.

## Integration Points
- Runtime regression test in the LoongArch LASX target bucket.
- Completes the signed/unsigned and even/odd matrix alongside the other `xvsubwev`/`xvsubwod` files.
- Useful for validating both builtin expansion and semantic lowering.

## Risks
- Semantic coverage is strong for handpicked edge cases but not exhaustive.
- The test relies on implementation-defined-looking object punning patterns, guarded only by the compiler options.
- Because all expectations are embedded constants, review burden is high for future edits.

## Test/Build Signals
- `dg-options "-mlasx -w -fno-strict-aliasing"`.
- Passes by running to completion with no harness abort.
- No tree or assembler dump expectations are attached.
