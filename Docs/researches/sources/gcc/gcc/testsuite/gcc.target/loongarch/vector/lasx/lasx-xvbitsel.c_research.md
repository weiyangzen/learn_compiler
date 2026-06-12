# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvbitsel.c

## Purpose
This test validates the LASX bit-select vector intrinsic, checking that `xvbitsel.v` chooses bits from two source vectors according to a mask vector. It targets the generic vector-select form rather than width-specific bit-index operations.

## Important APIs/data structures
- `__lasx_xvbitsel_v`: the single LASX intrinsic under test.
- `__m256i_op0`, `__m256i_op1`: candidate source vectors.
- `__m256i_op2`: mask/select vector controlling which source contributes each bit.
- `ASSERTEQ_64(__LINE__, expected, actual)` and `__m256i` from the shared harness and LASX header.

## Control flow
`main` runs six explicit cases. Each case seeds all three operands, computes a manually derived expected blend in `__m256i_result`, invokes `__lasx_xvbitsel_v`, and checks equality. The cases cover all-zero inputs, sparse masks, all-ones masks, and mixed masks that select bits from both sources inside the same 64-bit lane.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- GCC target testsuite support for LoongArch LASX compilation

## Integration points
This file sits in the LASX regression suite as the primary coverage point for vector bit selection. It exercises builtin declaration, three-operand vector calling conventions, and backend lowering for a blend-like operation that is likely reused by optimized code generation patterns.

## Risks
- Only six scenarios are covered, so corner cases around unusual mask patterns or optimizer transformations may remain untested.
- Because results are given as constants, the test is concise but offers no derived explanation for failures beyond the mismatching line.
- The file's semantics depend on the exact interpretation of the mask bits; future maintainers need LASX familiarity to extend it safely.

## Test/build signals
- Build signal: successful compile under `-mlasx` confirms intrinsic availability.
- Pass signal: six `ASSERTEQ_64` validations must hold.
- Integration signal: this file is narrower than the bit-set/clear/reverse tests, but it uniquely covers the three-operand bit-selection instruction family.
