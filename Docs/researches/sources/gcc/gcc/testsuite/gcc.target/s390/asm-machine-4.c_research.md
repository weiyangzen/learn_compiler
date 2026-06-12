# Research: sources/gcc/gcc/testsuite/gcc.target/s390/asm-machine-4.c

## Purpose
This compile-only s390 test focuses on s390 machine-specific asm operands and uses testsuite
directives to verify backend behavior instead of program output. The source drives the backend
through helper routines such as foo.

## Important APIs/Data Structures
Defined functions: foo. Attributes/annotations affecting codegen: __attribute__.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 1 function(s), with prominent entry points foo.

## Dependencies
Build-time gating comes from directives such as { dg-require-effective-target target_attribute }; {
dg-options "-march=z13 -mzarch" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-require-effective-target target_attribute }; { dg-options
"-march=z13 -mzarch" }; { dg-final { scan-assembler-times "\t\.machine \"z13\"" 1 } }; { dg-final {
scan-assembler-times "\t\.machinemode zarch" 2 } }; { dg-final { scan-assembler-times "\t\.machine
push" 1 } }; { dg-final { scan-assembler-times "\t\.machine pop" 1 } }; { dg-final { scan-assembler-
times "\t\.machine \"z10\"" 1 } }; { dg-final { scan-assembler-times "\t\.machinemode push" 1 } }.
