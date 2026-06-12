# Research: sources/gcc/gcc/testsuite/gcc.target/s390/arch13/bitops-1.c

## Purpose
This compile-only s390 test focuses on backend code generation details and uses testsuite directives
to verify backend behavior instead of program output. The source drives the backend through helper
routines such as ncrk, ncgrk, ocrk, ocgrk.

## Important APIs/Data Structures
Defined functions: ncrk, ncgrk, ocrk, ocgrk, nnrk, nngrk, nork, nogrk. File-scope state or
declarations include int i32, i32 = a & ~b, i32 = a | ~b.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 10 function(s), with prominent entry points ncrk,
ncgrk, ocrk, ocgrk, nnrk. Return statements appear 5 time(s), which is typical for concise backend
probes.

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
DejaGnu directives present: { dg-do compile }; { dg-final { scan-assembler-times "\tncrk\t" 1 } }; {
dg-final { scan-assembler-times "\tncgrk\t" 1 } }; { dg-final { scan-assembler-times "\tocrk\t" 1 }
}; { dg-final { scan-assembler-times "\tocgrk\t" 1 } }; { dg-final { scan-assembler-times "\tnnrk\t"
1 } }; { dg-final { scan-assembler-times "\tnngrk\t" 1 } }; { dg-final { scan-assembler-times
"\tnork\t" 1 } }.
