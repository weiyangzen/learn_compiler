# Research: sources/gcc/gcc/testsuite/gcc.target/s390/ccor.c

## Purpose
This compile-only s390 test focuses on s390 condition-code boolean combination and uses testsuite
directives to verify backend behavior instead of program output.

## Important APIs/Data Structures
Standalone declarations/prototypes: volatile. Preprocessor helpers/macros: GENFUN1, GENFUN2,
GENFUN3.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. Return statements appear 3 time(s), which is typical for concise backend
probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-O3 -march=zEC12 -mzarch" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex. Volatile objects or inline asm are
used to pin backend behavior, which increases sensitivity to calling convention and register
allocator changes.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-O3 -march=zEC12 -mzarch" }; { dg-final
{ scan-assembler {locrne} } }; { dg-final { scan-assembler {locrnl} } }; { dg-final { scan-assembler
{locrnh} } }; { dg-final { scan-assembler {locro} } }; { dg-final { scan-assembler {locrnle} } }; {
dg-final { scan-assembler {locrhe} } }.
