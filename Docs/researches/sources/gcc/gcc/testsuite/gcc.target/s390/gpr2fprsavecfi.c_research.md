# Research: sources/gcc/gcc/testsuite/gcc.target/s390/gpr2fprsavecfi.c

## Purpose
This compile-only s390 test focuses on s390 call frame information around gpr/fpr saves and uses
testsuite directives to verify backend behavior instead of program output. The source drives the
backend through helper routines such as foo.

## Important APIs/Data Structures
Defined functions: foo. Standalone declarations/prototypes: __builtin_memcpy. File-scope state or
declarations include char *gl[100], long r = 0, char bla[100], int i. Target or libc/compiler
builtins used here include __builtin_memcpy.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 1 function(s), with prominent entry points foo.
Visible branching/loop structure includes 1 `for` occurrence(s). Return statements appear 1 time(s),
which is typical for concise backend probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-O3 -march=z10 -mzarch -fdwarf2-cfi-
asm" }. Successful compilation also depends on the backend exposing the referenced builtin entry
points and target feature sets.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex. Backend builtin renaming or altered
expansion semantics would invalidate the intended coverage quickly.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-O3 -march=z10 -mzarch -fdwarf2-cfi-
asm" }; { dg-final { scan-assembler-not "cfi_def_cfa_register" } }; { dg-final { scan-assembler
"cfi_register" } }; { dg-final { scan-assembler "cfi_def_cfa_offset" } }. The file contains negative
assembly assertions, so forbidden patterns are as important as required ones.
