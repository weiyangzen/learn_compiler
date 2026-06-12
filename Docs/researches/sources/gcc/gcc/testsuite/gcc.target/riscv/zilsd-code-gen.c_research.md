# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zilsd-code-gen.c

## Purpose
This compile-only RISC-V test focuses on aligned load/store pair selection for Zilsd and uses
testsuite directives to verify backend behavior instead of program output. The source drives the
backend through helper routines such as foo1, foo2.

## Important APIs/Data Structures
Defined functions: foo1, foo2. File-scope state or declarations include long long g, g = a.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 2 function(s), with prominent entry points foo1,
foo2. Return statements appear 1 time(s), which is typical for concise backend probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-march=rv32i_zilsd -mabi=ilp32" }; {
dg-skip-if "" { *-*-* } { "-O0" } }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RISC-V backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex. Its validity depends on skip logic
staying aligned with optimizer levels and effective-target predicates.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-march=rv32i_zilsd -mabi=ilp32" }; {
dg-skip-if "" { *-*-* } { "-O0" } }; { dg-final { scan-assembler-times "ld\t" 1 } }; { dg-final {
scan-assembler-times "sd\t" 1 } }.
