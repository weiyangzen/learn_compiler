# Research: sources/gcc/gcc/testsuite/gcc.target/s390/hotpatch-27.c

## Purpose
This compile-only s390 test focuses on s390 function hotpatch padding and diagnostics and uses
testsuite directives to verify backend behavior instead of program output.

## Important APIs/Data Structures
Standalone declarations/prototypes: __builtin_unreachable. Target or libc/compiler builtins used
here include __builtin_unreachable. Attributes/annotations affecting codegen: __attribute__.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector.

## Dependencies
Build-time gating comes from directives such as { dg-options "-O3 -mzarch -mhotpatch=1,2" }.
Successful compilation also depends on the backend exposing the referenced builtin entry points and
target feature sets.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex. Backend builtin renaming or altered
expansion semantics would invalidate the intended coverage quickly.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-O3 -mzarch -mhotpatch=1,2" }; { dg-
final { scan-assembler "pre-label NOPs" } }; { dg-final { scan-assembler "^\[^.\].*:\n.*post-
label.*(2 halfwords).*\n\(\(.L.*:\n\)\|\(\[\[:space:\]\]*.cfi_.*\n\)\)*\[\[:space:\]\]*nop\t0" } };
{ dg-final { scan-assembler-times "nopr\t%r0" 1 } }; { dg-final { scan-assembler-times "nop\t0" 1 }
}; { dg-final { scan-assembler-not "brcl\t0, 0" } }; { dg-final { scan-assembler "alignment for
hotpatch" } }. The file contains negative assembly assertions, so forbidden patterns are as
important as required ones.
