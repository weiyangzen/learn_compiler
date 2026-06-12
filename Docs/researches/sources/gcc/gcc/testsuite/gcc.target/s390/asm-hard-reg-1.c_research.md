# Research: sources/gcc/gcc/testsuite/gcc.target/s390/asm-hard-reg-1.c

## Purpose
This compile-only s390 test focuses on s390 hard-register inline-asm constraints and uses testsuite
directives to verify backend behavior instead of program output. The source drives the backend
through helper routines such as test_in_1, test_in_2, test_in_3, test_out_1.

## Important APIs/Data Structures
Defined functions: test_in_1, test_in_2, test_in_3, test_out_1, test_out_2, test_inout_1. Standalone
declarations/prototypes: foo. File-scope state or declarations include int x, int y.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 6 function(s), with prominent entry points
test_in_1, test_in_2, test_in_3, test_out_1, test_out_2. Return statements appear 6 time(s), which
is typical for concise backend probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-O2 -march=z13 -mzarch" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source. `check-function-bodies` comments couple source
functions to regular-expression expectations over emitted assembly.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex. Volatile objects or inline asm are
used to pin backend behavior, which increases sensitivity to calling convention and register
allocator changes.

## Test/Build Signals
DejaGnu directives present: { dg-do compile { target { lp64 } } }; { dg-options "-O2 -march=z13
-mzarch" }; { dg-final { check-function-bodies "**" "" "" } }.
