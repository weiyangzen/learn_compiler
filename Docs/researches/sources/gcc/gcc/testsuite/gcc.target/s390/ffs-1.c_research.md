# Research: sources/gcc/gcc/testsuite/gcc.target/s390/ffs-1.c

## Purpose
This compile-only s390 test focuses on s390 ffs/bit-scan lowering and uses testsuite directives to
verify backend behavior instead of program output. The source drives the backend through helper
routines such as fool, foo.

## Important APIs/Data Structures
Defined functions: fool, foo. Standalone declarations/prototypes: __builtin_ffsl, __builtin_ffs.
Target or libc/compiler builtins used here include __builtin_ffs, __builtin_ffsl.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 2 function(s), with prominent entry points fool,
foo. Return statements appear 2 time(s), which is typical for concise backend probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-march=z10" }. Successful compilation
also depends on the backend exposing the referenced builtin entry points and target feature sets.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex. Backend builtin renaming or altered
expansion semantics would invalidate the intended coverage quickly.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-march=z10" }; { dg-final { scan-
assembler-not "brasl" } }. The file contains negative assembly assertions, so forbidden patterns are
as important as required ones.
