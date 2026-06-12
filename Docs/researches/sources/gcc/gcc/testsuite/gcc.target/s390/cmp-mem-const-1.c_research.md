# Research: sources/gcc/gcc/testsuite/gcc.target/s390/cmp-mem-const-1.c

## Purpose
This compile-only s390 test focuses on s390 compare-against-memory lowering and uses testsuite
directives to verify backend behavior instead of program output. The source drives the backend
through helper routines such as foo.

## Important APIs/Data Structures
Defined functions: foo. File-scope state or declarations include long a, unsigned b : 1, unsigned c
: 1.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 1 function(s), with prominent entry points foo.
Return statements appear 1 time(s), which is typical for concise backend probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-O1 -march=z13 -mzarch -fdump-rtl-
combine-details" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile { target { lp64 } } }; { dg-options "-O1 -march=z13
-mzarch -fdump-rtl-combine-details" }; { dg-final { scan-assembler-not {\tclc\t} } }; { dg-final {
scan-rtl-dump "narrow comparison from mode DI to QI" "combine" } }. The file contains negative
assembly assertions, so forbidden patterns are as important as required ones.
