# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zero-scratch-regs-2.c

## Purpose
This compile-only RISC-V test focuses on zero register scratch allocation behavior and uses
testsuite directives to verify backend behavior instead of program output. The source drives the
backend through helper routines such as foo.

## Important APIs/Data Structures
Defined functions: foo.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 1 function(s), with prominent entry points foo.

## Dependencies
Build-time gating comes from directives such as { dg-options "-march=rv64gc -mabi=lp64 -O2 -fzero-
call-used-regs=all-gpr" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RISC-V backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-march=rv64gc -mabi=lp64 -O2 -fzero-
call-used-regs=all-gpr" }; { dg-final { scan-assembler-not {\mvsetvli} } }; { dg-final { scan-
assembler "li\[ \t\]*t0,0" } }; { dg-final { scan-assembler "li\[ \t\]*t1,0" } }; { dg-final { scan-
assembler "li\[ \t\]*t2,0" } }; { dg-final { scan-assembler "li\[ \t\]*a0,0" } }; { dg-final { scan-
assembler "li\[ \t\]*a1,0" } }. The file contains negative assembly assertions, so forbidden
patterns are as important as required ones.
