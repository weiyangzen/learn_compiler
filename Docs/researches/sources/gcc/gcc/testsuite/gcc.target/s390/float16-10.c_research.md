# Research: sources/gcc/gcc/testsuite/gcc.target/s390/float16-10.c

## Purpose
This compile-only s390 test focuses on s390 _Float16 ABI and code generation and uses testsuite
directives to verify backend behavior instead of program output. The source drives the backend
through helper routines such as copysign_reg, copysign_mem.

## Important APIs/Data Structures
Defined functions: copysign_reg, copysign_mem. Standalone declarations/prototypes:
__builtin_copysignf16. Target or libc/compiler builtins used here include __builtin_copysignf16.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 2 function(s), with prominent entry points
copysign_reg, copysign_mem. Return statements appear 2 time(s), which is typical for concise backend
probes.

## Dependencies
Build-time gating comes from directives such as { dg-require-effective-target s390_mvx }; { dg-
options "-O2" }. Successful compilation also depends on the backend exposing the referenced builtin
entry points and target feature sets.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source. `check-function-bodies` comments couple source
functions to regular-expression expectations over emitted assembly.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex. Backend builtin renaming or altered
expansion semantics would invalidate the intended coverage quickly.

## Test/Build Signals
DejaGnu directives present: { dg-do compile { target float16 } }; { dg-require-effective-target
s390_mvx }; { dg-options "-O2" }; { dg-final { check-function-bodies "**" "" "" } }.
