# Research: sources/gcc/gcc/testsuite/gcc.target/s390/combine-shift-rotate-add-mod.c

## Purpose
This compile-only s390 test focuses on backend code generation details and uses testsuite directives
to verify backend behavior instead of program output. The source drives the backend through helper
routines such as rotlmodp, shiftmodp, shiftp.

## Important APIs/Data Structures
Defined functions: rotlmodp, shiftmodp, shiftp. Standalone declarations/prototypes: return. File-
scope state or declarations include sh = sh + 4097.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 3 function(s), with prominent entry points
rotlmodp, shiftmodp, shiftp. Return statements appear 3 time(s), which is typical for concise
backend probes.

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
DejaGnu directives present: { dg-options "-O1 -m64" }; { dg-final { scan-assembler-not
"risbg\t%r.+,.*63" } }; { dg-final { scan-assembler "rllg\t%r.+,3.%r.+" } }; { dg-final { scan-
assembler "sllg\t%r.+,2.%r.+" } }; { dg-final { scan-assembler "sllg\t%r.+,1.%r.+" } }. The file
contains negative assembly assertions, so forbidden patterns are as important as required ones.
