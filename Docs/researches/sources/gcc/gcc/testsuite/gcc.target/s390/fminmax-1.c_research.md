# Research: sources/gcc/gcc/testsuite/gcc.target/s390/fminmax-1.c

## Purpose
This compile-only s390 test focuses on s390 floating min/max selection and uses testsuite directives
to verify backend behavior instead of program output. The source drives the backend through helper
routines such as dofmaxl, dofminl, dofmax, dofmin.

## Important APIs/Data Structures
Defined functions: dofmaxl, dofminl, dofmax, dofmin, dofmaxf, dofminf. Standalone
declarations/prototypes: __builtin_fmaxl, __builtin_fminl, __builtin_fmax, __builtin_fmin,
__builtin_fmaxf, __builtin_fminf. Target or libc/compiler builtins used here include __builtin_fmax,
__builtin_fmaxf, __builtin_fmaxl, __builtin_fmin, __builtin_fminf, __builtin_fminl.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 6 function(s), with prominent entry points
dofmaxl, dofminl, dofmax, dofmin, dofmaxf. Return statements appear 6 time(s), which is typical for
concise backend probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-O2 -march=z14 -mzarch -fno-trapping-
math" }. Successful compilation also depends on the backend exposing the referenced builtin entry
points and target feature sets.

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
DejaGnu directives present: { dg-do compile }; { dg-options "-O2 -march=z14 -mzarch -fno-trapping-
math" }; { dg-final { check-function-bodies "**" "" } }.
