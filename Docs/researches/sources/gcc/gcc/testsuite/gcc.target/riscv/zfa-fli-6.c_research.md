# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zfa-fli-6.c

## Purpose
This compile-only RISC-V test focuses on Zfa floating-point instruction selection and constant
materialization and uses testsuite directives to verify backend behavior instead of program output.

## Important APIs/Data Structures
Preprocessor helpers/macros: TYPE_h, DECL_TYPE, DECL_FUNC, DECL_FINITE_FUNCS. Target or
libc/compiler builtins used here include __builtin_inff16, __builtin_nanf16.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. Return statements appear 1 time(s), which is typical for concise backend
probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-march=rv64imf_zfa_zfhmin -mabi=lp64f"
{ target { rv64 } } }; { dg-options "-march=rv32imf_zfa_zfhmin -mabi=ilp32f" { target { rv32 } } };
{ dg-skip-if "" { *-*-* } {"-O0" "-Og" "-Oz"} }. Successful compilation also depends on the backend
exposing the referenced builtin entry points and target feature sets.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RISC-V backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex. Its validity depends on skip logic
staying aligned with optimizer levels and effective-target predicates. Backend builtin renaming or
altered expansion semantics would invalidate the intended coverage quickly.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-march=rv64imf_zfa_zfhmin -mabi=lp64f"
{ target { rv64 } } }; { dg-options "-march=rv32imf_zfa_zfhmin -mabi=ilp32f" { target { rv32 } } };
{ dg-skip-if "" { *-*-* } {"-O0" "-Og" "-Oz"} }; { dg-final { scan-assembler-not "fli\\.h\t" } }.
The file contains negative assembly assertions, so forbidden patterns are as important as required
ones.
