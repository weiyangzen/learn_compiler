# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zfa-fleq-fltq.c

## Purpose
This compile-only RISC-V test focuses on Zfa floating-point instruction selection and constant
materialization and uses testsuite directives to verify backend behavior instead of program output.
The source drives the backend through helper routines such as foo.

## Important APIs/Data Structures
Defined functions: foo. Standalone declarations/prototypes: abort. File-scope state or declarations
include extern float a, b, extern double c, d. Target or libc/compiler builtins used here include
__builtin_isless, __builtin_islessequal.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 1 function(s), with prominent entry points foo.
Visible branching/loop structure includes 1 `if` occurrence(s).

## Dependencies
Build-time gating comes from directives such as { dg-options "-march=rv32imafdc_zfa -mabi=ilp32d" {
target { rv32 } } }; { dg-options "-march=rv64imafdc_zfa -mabi=lp64d" { target { rv64 } } }.
Successful compilation also depends on the backend exposing the referenced builtin entry points and
target feature sets.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RISC-V backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex. Backend builtin renaming or altered
expansion semantics would invalidate the intended coverage quickly.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-march=rv32imafdc_zfa -mabi=ilp32d" {
target { rv32 } } }; { dg-options "-march=rv64imafdc_zfa -mabi=lp64d" { target { rv64 } } }; { dg-
final { scan-assembler-times {\mfleq\.s\M} 1 } }; { dg-final { scan-assembler-times {\mfltq\.s\M} 1
} }; { dg-final { scan-assembler-times {\mfleq\.d\M} 1 } }; { dg-final { scan-assembler-times
{\mfltq\.d\M} 1 } }.
