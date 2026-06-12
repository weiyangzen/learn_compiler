# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvclz.c

## Purpose
This file validates LASX count-leading-zeros intrinsics for byte, halfword, word, and doubleword elements. It ensures the compiler correctly implements unary leading-zero count semantics across lane sizes.

## Important APIs/data structures
- `__lasx_xvclz_b`, `__lasx_xvclz_h`, `__lasx_xvclz_w`, `__lasx_xvclz_d`
- `__m256i` vectors for source data and expected/actual per-lane counts
- `ASSERTEQ_64(__LINE__, expected, actual)` from the shared SIMD test harness
- Carefully chosen operand patterns such as zeros, all-ones, powers of two, and mixed constants that expose different leading-zero counts

## Control flow
`main` is a linear sequence of 44 assertions. Every case writes `__m256i_op0`, records the expected count vector in `__m256i_result`, invokes one `__lasx_xvclz_*` intrinsic, and verifies equality. The file covers all-zero edge cases, saturated values, partial-width high bits, and mixed-content vectors that produce varied counts across lanes.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- GCC DejaGnu target-test infrastructure for compiling and running LASX-specific tests

## Integration points
This test is part of the LoongArch LASX backend correctness suite. It exercises unary builtin lowering, result typing, and lane-width-specific semantics for leading-zero counts, complementing the leading-one test and broadening coverage beyond simple bit mutation instructions.

## Risks
- Expected count vectors are handwritten and can be difficult to audit visually.
- The test does not verify emitted assembly mnemonics.
- Although the case count is high, it still samples rather than exhaustively enumerates all bit patterns.

## Test/build signals
- Build signal: requires successful compilation with `-mlasx` and LASX intrinsics available.
- Pass signal: all 44 `ASSERTEQ_64` checks succeed.
- Coverage signal: this is one of the densest unary-intrinsic tests in the subset, with broader assertion count than `lasx-xvclo.c`.
