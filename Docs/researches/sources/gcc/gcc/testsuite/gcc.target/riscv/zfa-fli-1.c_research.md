# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zfa-fli-1.c

## Purpose
This compile-only RISC-V test focuses on Zfa floating-point instruction selection and constant
materialization and uses testsuite directives to verify backend behavior instead of program output.
The source drives the backend through helper routines such as foo_positive_d, foo_positive_s.

## Important APIs/Data Structures
Defined functions: foo_positive_d, foo_positive_s. Feature-detection macros referenced: __riscv_zfa.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 2 function(s), with prominent entry points
foo_positive_d, foo_positive_s. Return statements appear 2 time(s), which is typical for concise
backend probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-march=rv64imfd_zfa -mabi=lp64d" {
target { rv64 } } }; { dg-options "-march=rv32imfd_zfa -mabi=ilp32d" { target { rv32 } } }; { dg-
skip-if "" { *-*-* } {"-O0" "-O1" "-Os" "-Og" "-Oz"} }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RISC-V backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex. Its validity depends on skip logic
staying aligned with optimizer levels and effective-target predicates.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-march=rv64imfd_zfa -mabi=lp64d" {
target { rv64 } } }; { dg-options "-march=rv32imfd_zfa -mabi=ilp32d" { target { rv32 } } }; { dg-
skip-if "" { *-*-* } {"-O0" "-O1" "-Os" "-Og" "-Oz"} }; { dg-final { scan-assembler-times
"fli\\.s\t" 3 } }; { dg-final { scan-assembler-times "fli\\.d\t" 3 } }. Preprocessor `#error` lines
act as compile-time assertions about target feature macros.
