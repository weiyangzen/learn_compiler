# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zmmul-2.c

## Purpose
This compile-only RISC-V test focuses on multiply-only extension code generation and uses testsuite
directives to verify backend behavior instead of program output. The source drives the backend
through helper routines such as foo1, foo2, foo3.

## Important APIs/Data Structures
Defined functions: foo1, foo2, foo3.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 3 function(s), with prominent entry points foo1,
foo2, foo3. Return statements appear 3 time(s), which is typical for concise backend probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-march=rv32iafdc_zmmul -mabi=ilp32" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RISC-V backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-march=rv32iafdc_zmmul -mabi=ilp32" };
{ dg-final { scan-assembler-times "mul\t" 1 } }; { dg-final { scan-assembler-not "div\t" } }; { dg-
final { scan-assembler-not "rem\t" } }. The file contains negative assembly assertions, so forbidden
patterns are as important as required ones.
