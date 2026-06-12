# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvsll.c

## Purpose
This file tests the variable-count LASX left-shift intrinsics for byte, halfword, word, and doubleword lanes. Shift counts come from a second vector operand, and the expected outputs verify that per-lane shifting behaves correctly across different widths and count patterns.

## Important APIs and data structures
- `__lasx_xvsll_b`, `__lasx_xvsll_h`, `__lasx_xvsll_w`, `__lasx_xvsll_d`: variable shift-left intrinsics under test.
- `__m256i`: holds input data, shift counts, outputs, and expected vectors.
- `ASSERTEQ_64(__LINE__, expected, actual)`: correctness check macro.

The cases suggest that only certain bits of the shift-count lanes are semantically relevant, because some large or all-ones count patterns still produce nontrivial deterministic results. That masking behavior is inferred from the examples in the file.

## Control flow
`main()` contains a flat list of cases:
- populate `__m256i_op0` with source data;
- populate `__m256i_op1` with per-lane shift counts;
- populate `__m256i_result` with the expected shifted vector;
- call one `__lasx_xvsll_*`;
- assert equality.

The file alternates among width variants rather than presenting a single clean block per width. That makes it better as a broad regression source than as human documentation.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- `dg-options "-mlasx -w -fno-strict-aliasing"`

The unused scalar and floating-vector locals are inherited from the common template used by these tests.

## Integration points
This test belongs to the LoongArch LASX GCC testsuite and exercises the runtime semantics of shift-left-by-vector-count operations. Its main integration value is verifying the connection between:
- intrinsic front-end declarations;
- backend lowering of variable shifts;
- final lane-wise results on execution.

It complements `lasx-xvslli.c`, which covers the immediate-count forms.

## Risks
- The file relies on raw constants, so the intended lane-wise count masking rules are implicit rather than described.
- Width variants are interleaved, which makes targeted debugging slower when only one intrinsic form regresses.
- Example coverage is good but not exhaustive for every possible count pattern.
- The test does not distinguish whether a failure is caused by count-lane decoding, data-lane handling, or instruction selection.

## Test/build signals
- Positive signal: all four variable-count shift widths are exercised.
- Positive signal: cases include zero counts, all-ones counts, patterned counts, and nonzero mixed outputs.
- Build signal: LASX is explicitly required by `-mlasx`.
- Runtime signal: success depends on passing all `ASSERTEQ_64` comparisons and reaching `return 0`.
