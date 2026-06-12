# Research: sources/gcc/gcc/testsuite/gcc.target/s390/atomic-align-2.c

## Purpose
This compile-only s390 test focuses on s390 atomic alignment handling and uses testsuite directives
to verify backend behavior instead of program output. The source drives the backend through helper
routines such as foo.

## Important APIs/Data Structures
Defined functions: foo. Standalone declarations/prototypes: bar. File-scope state or declarations
include _Atomic unsigned __int128 x. Target or libc/compiler builtins used here include
__builtin_abort.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 1 function(s), with prominent entry points foo.
Visible branching/loop structure includes 1 `if` occurrence(s).

## Dependencies
Build-time gating comes from directives such as { dg-options "-O -std=c11" }. Successful compilation
also depends on the backend exposing the referenced builtin entry points and target feature sets.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source. Runtime variants integrate with the simulator or
execution environment by using abort-based pass/fail signaling.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex. Backend builtin renaming or altered
expansion semantics would invalidate the intended coverage quickly.

## Test/Build Signals
DejaGnu directives present: { dg-do compile { target int128 } }; { dg-options "-O -std=c11" }; { dg-
final { scan-assembler-not {abort} } }. Runtime failure is reported through `abort`, so an exit
without abort is the success condition. The file contains negative assembly assertions, so forbidden
patterns are as important as required ones.
