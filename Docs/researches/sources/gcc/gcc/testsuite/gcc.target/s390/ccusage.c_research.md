# Research: sources/gcc/gcc/testsuite/gcc.target/s390/ccusage.c

## Purpose
This compile-only s390 test focuses on s390 condition-code lifetimes and uses testsuite directives
to verify backend behavior instead of program output. The source drives the backend through helper
routines such as fu, bar, foo.

## Important APIs/Data Structures
Defined functions: fu, bar, foo. Standalone declarations/prototypes: volatile, return, dummy. File-
scope state or declarations include int cc, int a. Attributes/annotations affecting codegen:
__attribute__.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 3 function(s), with prominent entry points fu,
bar, foo. Visible branching/loop structure includes 2 `if` occurrence(s). Return statements appear 4
time(s), which is typical for concise backend probes.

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
{ scan-assembler-not {ipm} } }. The file contains negative assembly assertions, so forbidden
patterns are as important as required ones.
