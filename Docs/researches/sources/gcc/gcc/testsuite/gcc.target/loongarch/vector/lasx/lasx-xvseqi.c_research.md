# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvseqi.c

## Purpose
This file validates the immediate-form equality intrinsics `__lasx_xvseqi_b`, `__lasx_xvseqi_h`, `__lasx_xvseqi_w`, and `__lasx_xvseqi_d`. It checks whether each lane is compared correctly against a compile-time scalar constant and whether the resulting mask lanes are emitted in the expected all-ones or zero form.

## Important APIs/Data Structures
- `__m256i`: active input and result container.
- `__lasx_xvseqi_b/h/w/d(vec, imm)`: compare-equal-to-immediate intrinsics.
- `ASSERTEQ_64(__LINE__, expected, actual)`: shared vector assertion helper.

The immediate constants are the distinguishing input here. The file uses both positive and negative literals, often around small signed values, to stress immediate handling.

## Control Flow
`main` consists of repeated case blocks with no internal branching:
1. Initialize one vector input.
2. Initialize the expected mask vector.
3. Call one `__lasx_xvseqi_*` intrinsic with a constant immediate.
4. Assert that the mask matches.

Most cases are mismatches that should yield zero masks, but some cases validate partial or complete matches. The coverage spans byte, halfword, word, and doubleword widths so the same raw bits can be interpreted against different immediate-lane sizes.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- `-mlasx -w -fno-strict-aliasing`

This file depends on correct constant folding, builtin validation, and backend encoding for immediate compare instructions.

## Integration Points
- GCC intrinsic support for compare-immediate LASX builtins.
- Backend instruction selection and immediate encoding.
- The common SIMD correctness harness used by adjacent LASX tests.

It complements `lasx-xvseq.c` by isolating the path where one operand is an encoded constant rather than another vector.

## Risks
- Immediate interpretation bugs can be hard to distinguish from bad expectations because both appear as simple mask mismatches.
- The test set is manually chosen and concentrated around small constants, so exotic edge values may remain uncovered.
- As in other files here, vector storage punning assumes the GCC testsuite environment and is not a general portability pattern.

## Test/Build Signals
- Success: every immediate compare produces the expected mask and `main` returns `0`.
- Failure: `ASSERTEQ_64` reports the failing call site by line.
- Build signal: compiler rejection of a `__lasx_xvseqi_*` call or mishandling of its immediate operand points to intrinsic/frontend drift.
