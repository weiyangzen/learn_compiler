# Research: sources/gcc/gcc/testsuite/gcc.target/s390/global-array-element-pic2.c

## Purpose
This compile-only s390 test focuses on s390 global-array addressing edge cases and uses testsuite
directives to verify backend behavior instead of program output. The source drives the backend
through helper routines such as c.

## Important APIs/Data Structures
Defined functions: c. File-scope state or declarations include extern char *b, b = a + 4.
Attributes/annotations affecting codegen: __attribute__.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 1 function(s), with prominent entry points c.

## Dependencies
Build-time gating comes from directives such as { dg-options "-O1 -march=z10 -mzarch -fPIC" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-O1 -march=z10 -mzarch -fPIC" }; { dg-
final { scan-assembler "(?n)\n\tlgrl\t%r\\d+,a@GOTENT\n" { target lp64 } } }; { dg-final { scan-
assembler "(?n)\n\tlrl\t%r\\d+,a@GOTENT\n" { target { ! lp64 } } } }; { dg-final { scan-assembler-
not "(?n)\n\tlarl\t%r\\d+,a\[^@\]" } }. The file contains negative assembly assertions, so forbidden
patterns are as important as required ones.
