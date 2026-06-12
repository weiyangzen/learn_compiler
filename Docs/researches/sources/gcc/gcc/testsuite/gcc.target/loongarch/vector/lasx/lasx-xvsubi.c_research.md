# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvsubi.c

## Purpose
This file is a runtime correctness test for immediate unsigned subtraction intrinsics in LASX. It checks that GCC handles subtract-immediate operations on byte, halfword, word, and doubleword lanes and preserves the expected modulo arithmetic results when immediates are encoded directly in the instruction form.

## Important APIs/Data Structures
- `__lasx_xvsubi_bu`, `__lasx_xvsubi_hu`, `__lasx_xvsubi_wu`, `__lasx_xvsubi_du`: immediate unsigned subtraction intrinsics.
- `__m256i`: vector storage used for operands and expected outputs.
- `ASSERTEQ_64`: shared checker from `simd_correctness_check.h`.
- Immediate constants ranging from `0x0` through `0x1f`: these are central to the test because the operation family is immediate-driven.

## Control Flow
`main()` is a linear list of 42 assertion blocks. Each block initializes one operand vector and one expected-result vector, invokes an intrinsic with a constant immediate, and compares the returned vector to the expectation.

Coverage is broad and width-grouped:
- 14 byte-unsigned immediate cases
- 5 halfword-unsigned immediate cases
- 13 word-unsigned immediate cases
- 10 doubleword-unsigned immediate cases

The chosen values probe zero immediates, small decrements, near-maximum immediates such as `0x1f`, and operands that force wraparound in selected lanes.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- GCC testsuite compile options `-mlasx -w -fno-strict-aliasing`

## Integration Points
- Complements `lasx-xvsub.c` by covering immediate subtract forms instead of vector-vector subtract forms.
- Focuses specifically on unsigned API variants, which matches the intrinsic names and the wraparound-style expected outputs in the file.
- Participates in the same LoongArch LASX regression suite and shares the common assertion/reporting harness.

## Risks
- Halfword coverage is relatively thin compared with byte and word coverage, so `hu`-specific backend bugs could be less likely to be caught.
- The test is runtime-semantic only and does not inspect emitted instruction mnemonics.
- Because expected values are handwritten for many immediates, maintenance mistakes in the corpus itself are possible, although the regular case structure makes review easier.

## Test/Build Signals
- Build signal: compile with LASX enabled and strict-aliasing warnings suppressed.
- Runtime signal: all 42 `ASSERTEQ_64` checks must pass.
- Coverage signal: the file’s strong spread of immediates, especially for `bu` and `wu`, makes it a practical regression corpus for immediate encoding plus per-lane arithmetic behavior.
