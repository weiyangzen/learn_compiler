# Research: sources/gcc/gcc/testsuite/gcc.target/s390/hotpatch-20.c

## Purpose
This compile-only s390 test focuses on s390 function hotpatch padding and diagnostics and uses
testsuite directives to verify backend behavior instead of program output. The source drives the
backend through helper routines such as hp1.

## Important APIs/Data Structures
Defined functions: hp1. Standalone declarations/prototypes: printf, hp2. Attributes/annotations
affecting codegen: __attribute__.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 1 function(s), with prominent entry points hp1.

## Dependencies
Includes: <stdio.h>. Build-time gating comes from directives such as { dg-options "-mzarch" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
Compile-only coverage can miss runtime miscompiles or ABI breakage if assembly shape still matches
the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-mzarch" }.
