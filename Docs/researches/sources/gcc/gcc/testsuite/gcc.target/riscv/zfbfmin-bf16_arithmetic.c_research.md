# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zfbfmin-bf16_arithmetic.c

## Purpose
This compile-only RISC-V test focuses on BF16/Zfbfmin arithmetic and conversion support and uses
testsuite directives to verify backend behavior instead of program output. The source drives the
backend through helper routines such as bf_add_bf, bf_sub_bf, bf_mul_bf, bf_div_bf.

## Important APIs/Data Structures
Defined functions: bf_add_bf, bf_sub_bf, bf_mul_bf, bf_div_bf, bf_add_const, const_sub_bf,
bf_mul_const, const_div_bf. File-scope state or declarations include extern __bf16 bf, extern __bf16
bf1, extern __bf16 bf2.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 10 function(s), with prominent entry points
bf_add_bf, bf_sub_bf, bf_mul_bf, bf_div_bf, bf_add_const.

## Dependencies
Build-time gating comes from directives such as { dg-options "-march=rv32i_zfbfmin -mabi=ilp32f
-mcmodel=medany -O" { target { rv32 } } }; { dg-options "-march=rv64i_zfbfmin -mabi=lp64f
-mcmodel=medany -O" { target { rv64 } } }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RISC-V backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-march=rv32i_zfbfmin -mabi=ilp32f
-mcmodel=medany -O" { target { rv32 } } }; { dg-options "-march=rv64i_zfbfmin -mabi=lp64f
-mcmodel=medany -O" { target { rv64 } } }; { dg-final { scan-assembler-times "fcvt.s.bf16" 14 } }; {
dg-final { scan-assembler-times "fcvt.bf16.s" 10 } }; { dg-final { scan-assembler-not "call" } }.
The file contains negative assembly assertions, so forbidden patterns are as important as required
ones.
