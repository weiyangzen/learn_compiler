# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvandn.c

## Purpose
This file checks the LASX vector AND-NOT form `__lasx_xvandn_v`. The expected constants show that it is testing the complement of the first operand ANDed with the second operand, which is a distinct boolean operation from plain `AND`.

## Important APIs/data structures
- `__m256i` is the active vector type for all cases.
- `__lasx_xvandn_v(__m256i_op0, __m256i_op1)` is the only intrinsic exercised.
- `ASSERTEQ_64(__LINE__, expected, actual)` is used after every call.
- Operands are seeded with full-width 64-bit chunks that include zeros, all-ones values, sparse masks, and mixed random-looking literals.

## Control flow
- `main` is a linear list of independent boolean test cases.
- Each case fully rewrites both operands and the expected result before invoking the intrinsic.
- The data set includes useful identity-style checks such as zero/zero, zero/nonzero, and patterned masks that make complement behavior observable without ambiguity.

## Dependencies
- `lasxintrin.h` provides the LASX types and intrinsic declaration.
- `../simd_correctness_check.h` provides the assertion helper.
- The DejaGNU compile options enable LASX and disable strict-aliasing assumptions needed by the initialization pattern.

## Integration points
- This source is part of the same LASX boolean test cluster as `xvand` and `xvandi`, but it targets the negated-operand form that often maps to a separate backend pattern.
- It integrates only with the GCC testsuite execution harness and does not interact with application code.
- The file is useful when validating boolean instruction selection because `AND-NOT` semantics are easy to reverse accidentally.

## Risks
- The main semantic risk is operand-order confusion: `(~op0) & op1` is not the same as `op0 & (~op1)`. This file’s hand-written expected values implicitly encode that distinction.
- Because the test is literal-driven, reading failures requires reconstructing the intended boolean algebra from packed constants rather than from named masks.
- Only the vector register-register form is covered; no immediate or commuted substitute is tested here.

## Test/build signals
- Build success requires a LASX-capable compiler configuration.
- Passing execution confirms the backend and runtime behavior match the expected `AND-NOT` semantics for the curated operand patterns.
- This file is a targeted signal for operand-order regressions that would not necessarily be caught by plain `AND` tests.

