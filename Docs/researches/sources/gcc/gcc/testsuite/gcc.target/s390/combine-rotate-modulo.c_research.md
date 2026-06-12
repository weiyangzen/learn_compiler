# Research: sources/gcc/gcc/testsuite/gcc.target/s390/combine-rotate-modulo.c

## Purpose
This compile-only s390 test focuses on s390 combine pass rotate recognition and uses testsuite
directives to verify backend behavior instead of program output. The source drives the backend
through helper routines such as shiftl, shiftll, shiftr, shiftrl.

## Important APIs/Data Structures
Defined functions: shiftl, shiftll, shiftr, shiftrl, rotlmod. Standalone declarations/prototypes:
return. File-scope state or declarations include sh %= 64.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 5 function(s), with prominent entry points
shiftl, shiftll, shiftr, shiftrl, rotlmod. Return statements appear 5 time(s), which is typical for
concise backend probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-O1 -m64" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-options "-O1 -m64" }; { dg-final { scan-assembler-not "risbg" } };
{ dg-final { scan-assembler-not "nilf" } }. The file contains negative assembly assertions, so
forbidden patterns are as important as required ones.
