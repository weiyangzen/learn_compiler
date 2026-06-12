# Research: sources/gcc/gcc/testsuite/gcc.target/s390/hotpatch-22.c

## Purpose
This compile-only s390 test focuses on s390 function hotpatch padding and diagnostics and uses
testsuite directives to verify backend behavior instead of program output. The source drives the
backend through helper routines such as hp1.

## Important APIs/Data Structures
Defined functions: hp1. Standalone declarations/prototypes: printf.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 1 function(s), with prominent entry points hp1.

## Dependencies
Includes: <stdio.h>. Build-time gating comes from directives such as { dg-options "-mzarch
-mhotpatch=0,1 -falign-functions=1024" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-mzarch -mhotpatch=0,1 -falign-
functions=1024" }; { dg-final { scan-assembler-not "alignment for hotpatch" } }. The file contains
negative assembly assertions, so forbidden patterns are as important as required ones.
