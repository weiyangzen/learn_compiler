# Research: sources/gcc/gcc/testsuite/gcc.target/s390/function-align2.c

## Purpose
This compile-only s390 test focuses on s390 function alignment directives and uses testsuite
directives to verify backend behavior instead of program output. The source drives the backend
through helper routines such as bar.

## Important APIs/Data Structures
Defined functions: bar. Attributes/annotations affecting codegen: __attribute__.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 1 function(s), with prominent entry points bar.

## Dependencies
Build-time gating comes from directives such as { dg-options "-Os -march=z13" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-Os -march=z13" }; { dg-final { scan-
assembler-times ".align\t8" 2 } }; { dg-final { scan-assembler-times ".align\t16" 1 } }.
