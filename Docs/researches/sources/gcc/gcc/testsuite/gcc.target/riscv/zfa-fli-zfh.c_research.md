# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zfa-fli-zfh.c

## Purpose
This compile-only RISC-V test focuses on Zfa floating-point instruction selection and constant
materialization and uses testsuite directives to verify backend behavior instead of program output.
The source drives the backend through helper routines such as foo_float16.

## Important APIs/Data Structures
Defined functions: foo_float16. File-scope state or declarations include volatile _Float16 a, a =
-1.0, a = 6.104e-5, a = 0.3125. Target or libc/compiler builtins used here include __builtin_inff16,
__builtin_nanf16.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 1 function(s), with prominent entry points
foo_float16.

## Dependencies
Build-time gating comes from directives such as { dg-options "-march=rv32imafdc_zfa_zfh -mabi=ilp32d
-O0" { target { rv32 } } }; { dg-options "-march=rv64imafdc_zfa_zfh -mabi=lp64d -O0" { target { rv64
} } }. Successful compilation also depends on the backend exposing the referenced builtin entry
points and target feature sets.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RISC-V backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex. Volatile objects or inline asm are
used to pin backend behavior, which increases sensitivity to calling convention and register
allocator changes. Backend builtin renaming or altered expansion semantics would invalidate the
intended coverage quickly.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-march=rv32imafdc_zfa_zfh -mabi=ilp32d
-O0" { target { rv32 } } }; { dg-options "-march=rv64imafdc_zfa_zfh -mabi=lp64d -O0" { target { rv64
} } }; { dg-final { scan-assembler-times {\mfli\.h\M} 32 } }.
