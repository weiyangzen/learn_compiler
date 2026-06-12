# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zfa-fmovh-fmovp.c

## Purpose
This compile-only RISC-V test focuses on Zfa floating-point instruction selection and constant
materialization and uses testsuite directives to verify backend behavior instead of program output.
The source drives the backend through helper routines such as foo.

## Important APIs/Data Structures
Defined functions: foo. Standalone declarations/prototypes: return.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 1 function(s), with prominent entry points foo.
Return statements appear 1 time(s), which is typical for concise backend probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-march=rv32g_zfa -mabi=ilp32 -O0
-mtune=sifive-p400-series" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RISC-V backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-march=rv32g_zfa -mabi=ilp32 -O0
-mtune=sifive-p400-series" }; { dg-final { scan-assembler-times "fmvp.d.x" 1 } }; { dg-final { scan-
assembler-times "fmvh.x.d" 1 } }.
