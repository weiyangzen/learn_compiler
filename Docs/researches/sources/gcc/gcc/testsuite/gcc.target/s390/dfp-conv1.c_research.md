# Research: sources/gcc/gcc/testsuite/gcc.target/s390/dfp-conv1.c

## Purpose
This compile-only s390 test focuses on s390 decimal floating-point support and uses testsuite
directives to verify backend behavior instead of program output. The source drives the backend
through helper routines such as foo, bar.

## Important APIs/Data Structures
Defined functions: foo, bar.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 2 function(s), with prominent entry points foo,
bar. Return statements appear 2 time(s), which is typical for concise backend probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-O3 -march=z10 -mzarch" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-O3 -march=z10 -mzarch" }; { dg-final {
scan-assembler-not "brasl" } }. The file contains negative assembly assertions, so forbidden
patterns are as important as required ones.
