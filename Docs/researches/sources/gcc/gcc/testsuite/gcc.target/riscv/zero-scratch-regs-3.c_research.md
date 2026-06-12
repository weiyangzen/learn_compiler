# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zero-scratch-regs-3.c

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
Build-time gating comes from directives such as { dg-options "-march=rv64gcv -mabi=lp64 -O2 -fzero-
call-used-regs=all" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RISC-V backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-march=rv64gcv -mabi=lp64 -O2 -fzero-
call-used-regs=all" }; { dg-final { scan-assembler "vsetvli\[ \t\]*t0,zero,e32,m1,tu,mu" } }; { dg-
final { scan-assembler "vmv.v.i\[ \t\]*v0,0" } }; { dg-final { scan-assembler "vmv.v.i\[ \t\]*v1,0"
} }; { dg-final { scan-assembler "vmv.v.i\[ \t\]*v2,0" } }; { dg-final { scan-assembler "vmv.v.i\[
\t\]*v3,0" } }; { dg-final { scan-assembler "vmv.v.i\[ \t\]*v4,0" } }.
