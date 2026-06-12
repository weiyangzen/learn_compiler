# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvfadd_d.c

## Purpose
Despite its filename, this file is a broader double-precision floating-point arithmetic test. It validates `__lasx_xvfadd_d`, `__lasx_xvfmul_d`, `__lasx_xvfsub_d`, and `__lasx_xvfdiv_d` with exact 64-bit lane expectations, including normal values, zeros, infinities, NaNs, and unusual raw bit patterns.

## Important APIs/Data Structures
- `__lasx_xvfadd_d`, `__lasx_xvfmul_d`, `__lasx_xvfsub_d`, `__lasx_xvfdiv_d`: LASX double-precision FP arithmetic intrinsics.
- `__m256d`: the active vector type for all executed arithmetic checks.
- `ASSERTEQ_64`: compares raw 64-bit lane representations, which matters for NaN/Inf payload handling and exact sign bits.
- The file initializes `__m256d` lanes by writing through `unsigned long *`, effectively treating the vectors as raw IEEE-754 bit containers.

## Control Flow
- `main` is a long straight-line list of independent arithmetic scenarios.
- The file starts with many `xvfadd_d` cases, then moves to `xvfmul_d`, then `xvfsub_d`, and finishes with `xvfdiv_d`.
- Every case writes two operand vectors and one expected result vector, invokes one intrinsic, and asserts exact bitwise equality.
- Cases deliberately include zeros, all-ones payloads, denormal-looking values, canonical NaNs, infinities, and mixed normal/exceptional combinations.

## Dependencies
- DejaGnu compile options: `-mlasx -w -fno-strict-aliasing`.
- `<lasxintrin.h>` for LASX floating-point intrinsic declarations.
- `../simd_correctness_check.h` for the equality helper.
- Behavior also implicitly depends on the target following the expected IEEE-754-style floating-point semantics encoded in the expected results.

## Integration Points
- Validates several related LASX FP arithmetic builtins in one place, not just addition.
- Bridges GCC builtin lowering with hardware/runtime floating-point behavior, especially around exceptional values.
- Because the comparison is bitwise, this file is useful for catching quiet/signaling NaN propagation differences, signed zero issues, and infinity handling regressions.

## Risks
- The filename understates the true scope; maintainers might miss that multiplication, subtraction, and division are also covered here.
- Raw bit initialization through aliasing is fragile without the local `-fno-strict-aliasing` protection.
- Exact NaN payload expectations can be architecture- or implementation-sensitive if underlying semantics ever diverge from the test’s assumptions.

## Test/Build Signals
- `-mlasx` is the required target capability flag.
- Passing means all bitwise `ASSERTEQ_64` checks succeed and `main` returns `0`.
- The presence of `xvfmul_d`, `xvfsub_d`, and `xvfdiv_d` later in the file is itself an important build/runtime signal that this source acts as a bundled FP arithmetic regression test, not an addition-only test.
