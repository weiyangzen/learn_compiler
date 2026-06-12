# Research: sources/gcc/gcc/testsuite/gcc.target/s390/hotpatch-25.c

## Purpose
This compile-only s390 test focuses on s390 function hotpatch padding and diagnostics and uses
testsuite directives to verify backend behavior instead of program output.

## Important APIs/Data Structures
Standalone declarations/prototypes: long. Attributes/annotations affecting codegen: __attribute__.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. Return statements appear 3 time(s), which is typical for concise backend
probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-mzarch" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-mzarch" }; { dg-final { scan-assembler
"pre-label.*(1 halfwords)" } }; { dg-final { scan-assembler "pre-label.*(4 halfwords)" } }; { dg-
final { scan-assembler "pre-label.*(16 halfwords)" } }; { dg-final { scan-assembler
"^\[^.\].*:\n.*post-label.*(2
halfwords).*\n\(\(.L.*:\n\)\|\(\[\[:space:\]\]*.cfi_.*\n\)\)*\[\[:space:\]\]*nopr\t" } }; { dg-final
{ scan-assembler "^\[^.\].*:\n.*post-label.*(8
halfwords).*\n\(\(.L.*:\n\)\|\(\[\[:space:\]\]*.cfi_.*\n\)\)*\[\[:space:\]\]*brcl\t0, 0" } }; { dg-
final { scan-assembler "^\[^.\].*:\n.*post-label.*(32
halfwords).*\n\(\(.L.*:\n\)\|\(\[\[:space:\]\]*.cfi_.*\n\)\)*\[\[:space:\]\]*brcl\t0, 0" } }.
