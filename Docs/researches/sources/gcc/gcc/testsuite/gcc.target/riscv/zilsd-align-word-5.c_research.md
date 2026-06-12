# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zilsd-align-word-5.c

## Purpose
This compile-only RISC-V test focuses on aligned load/store pair selection for Zilsd and uses
testsuite directives to verify backend behavior instead of program output. The source drives the
backend through helper routines such as load_ll4, store_ll4.

## Important APIs/Data Structures
Defined functions: load_ll4, store_ll4. File-scope state or declarations include *p = x.
Attributes/annotations affecting codegen: __attribute__.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 2 function(s), with prominent entry points
load_ll4, store_ll4. Return statements appear 1 time(s), which is typical for concise backend
probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-O2 -march=rv32i_zilsd -mabi=ilp32" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RISC-V backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-O2 -march=rv32i_zilsd -mabi=ilp32" };
{ dg-additional-options "-mno-strict-align -mzilsd-strict-align" }; { dg-final { scan-assembler-not
"ld\t" } }; { dg-final { scan-assembler-not "sd\t" } }. The file contains negative assembly
assertions, so forbidden patterns are as important as required ones.
