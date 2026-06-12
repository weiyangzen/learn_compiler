# Research: sources/gcc/gcc/testsuite/gcc.target/s390/ashr.c

## Purpose
This compile-only s390 test focuses on s390 arithmetic shift lowering and uses testsuite directives
to verify backend behavior instead of program output. The source drives the backend through helper
routines such as f.

## Important APIs/Data Structures
Defined functions: f. Standalone declarations/prototypes: e, return.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 1 function(s), with prominent entry points f.
Return statements appear 1 time(s), which is typical for concise backend probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-O2" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
Compile-only coverage can miss runtime miscompiles or ABI breakage if assembly shape still matches
the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-O2" }.
