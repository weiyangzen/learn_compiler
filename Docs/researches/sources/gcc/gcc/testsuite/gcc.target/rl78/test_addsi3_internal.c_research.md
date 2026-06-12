# Research: sources/gcc/gcc/testsuite/gcc.target/rl78/test_addsi3_internal.c

## Purpose
This compile-only RL78 test focuses on RL78 32-bit addition lowering and uses testsuite directives
to verify backend behavior instead of program output. The source drives the backend through helper
routines such as test1, test2, test3, test4.

## Important APIs/Data Structures
Defined functions: test1, test2, test3, test4. File-scope state or declarations include long l, v,
l++, l--, l += 10.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 4 function(s), with prominent entry points test1,
test2, test3, test4. Return statements appear 1 time(s), which is typical for concise backend
probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-Os" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RL78 backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-Os" }; { dg-final { scan-assembler-not
"addw ax, #0" } }; { dg-final { scan-assembler-not "addw ax, #-1" } }; { dg-final { scan-assembler
"decw ax" } }. The file contains negative assembly assertions, so forbidden patterns are as
important as required ones.
