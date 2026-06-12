# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvbitset.c

## Purpose
This file checks LASX variable-index bit-set intrinsics for all supported integer lane widths. It ensures GCC correctly sets one bit per element using positions supplied by a second vector operand.

## Important APIs/data structures
- `__lasx_xvbitset_b`, `__lasx_xvbitset_h`, `__lasx_xvbitset_w`, `__lasx_xvbitset_d`
- `__m256i` vectors used for source data, selector data, actual output, and expected output
- `ASSERTEQ_64(__LINE__, expected, actual)` from the shared SIMD test harness
- Selector vector `__m256i_op1`, whose lane contents determine the bit position to set

## Control flow
`main` is a straight-line battery of 40 assertion cases. For each one, the test writes lane constants into `__m256i_op0` and `__m256i_op1`, prepares the expected post-set vector, invokes the appropriate `__lasx_xvbitset_*` intrinsic, and compares results. The cases exercise zero inputs, all-ones operands, mixed bit patterns, and selectors that hit low and high positions within byte, halfword, word, and doubleword elements.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- GCC LoongArch LASX testsuite environment via the `dg-options` header

## Integration points
This is part of GCC's LoongArch vector regression coverage and stresses the variable-index path for bit-setting builtins. It validates frontend intrinsic declarations, backend operand interpretation, and instruction emission for `xvbitset.*` across element widths.

## Risks
- As with adjacent files, lane initialization relies on pointer punning and target layout assumptions.
- Coverage is broad but not exhaustive for every selector value.
- Since the file checks only semantic equality, it cannot detect a noncanonical but correct lowering sequence.

## Test/build signals
- Build signal: requires `-mlasx` support and a working `<lasxintrin.h>`.
- Pass signal: 40 `ASSERTEQ_64` comparisons must succeed.
- Coverage signal: paired with `lasx-xvbitseti.c`, this gives both register-index and immediate-index coverage for LASX bit-set operations.
