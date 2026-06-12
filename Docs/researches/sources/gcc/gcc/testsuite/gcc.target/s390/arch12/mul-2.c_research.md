# Research: sources/gcc/gcc/testsuite/gcc.target/s390/arch12/mul-2.c

## Purpose
This compile-only s390 test focuses on backend code generation details and uses testsuite directives
to verify backend behavior instead of program output. The source drives the backend through helper
routines such as mgrk, mg.

## Important APIs/Data Structures
Defined functions: mgrk, mg.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 2 function(s), with prominent entry points mgrk,
mg. Return statements appear 2 time(s), which is typical for concise backend probes.

## Dependencies
The file has no explicit includes; its primary dependency is the GCC testsuite harness and the named
target backend.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile { target int128 } }; { dg-final { scan-assembler-times
"\tmgrk\t" 1 } }; { dg-final { scan-assembler-times "\tmg\t" 1 } }.
