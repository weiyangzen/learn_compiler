# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/fold_mul_zero.c

## Purpose
Verifies constant folding of ACLE division or multiplication by zero. Each wrapper calls the `_x`, `_z`, `_m`, and scalar-immediate variants with one operand fixed to zero so GCC can fold the whole operation to a known zero vector while still respecting merge semantics.

## Important APIs/data structures
Visible helpers or generated entry points include s64_x_pg_op1, svmul_x, svdup_s64, s64_z_pg_op1, svmul_z, s64_m_pg_op1, svmul_m, s64_x_ptrue_op1, svptrue_b64, s64_z_ptrue_op1, s64_m_ptrue_op1, s64_x_pg_op2, s64_z_pg_op2, s64_m_pg_op2, and 34 more. Header dependencies visible in the file are "arm_sve.h". Local include integration points are sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/arm_sve.h. Important instruction mnemonics referenced by the checks are mov.

## Control flow
Control flow is intentionally minimal. Macros expand into many small wrappers whose only real operation is a shuffle, extract, or ACLE call, leaving the assembly directives to validate how GCC lowers each case.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives. It includes "arm_sve.h". Local source/template coupling is present through sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/arm_sve.h. `arm_sve.h` provides the ACLE SVE types and intrinsics being validated.

## Integration points
These checks sit at the boundary between generic GCC optimizations and the AArch64 backend. They start from ordinary C loops or vector constructors, then verify that constant folding, vectorization, and final instruction selection agree on a compact SVE or Neon lowering.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width. Merge variants (`_m`) are the subtle point because inactive lanes must still respect the predicate semantics even when the operation folds to zero.

## Test/build signals
`dg-do`: none. `dg-options`: "-O2". `dg-final` checks: 1 directive(s), including { dg-final { check-function-bodies "**" "" } }. The file is primarily compile/assemble-time and validates backend output through assembler regexes or `check-function-bodies` patterns.
