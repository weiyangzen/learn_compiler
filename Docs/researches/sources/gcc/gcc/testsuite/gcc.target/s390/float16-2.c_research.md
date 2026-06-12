# Research: sources/gcc/gcc/testsuite/gcc.target/s390/float16-2.c

## Purpose
This compile-only s390 test focuses on s390 _Float16 ABI and code generation and uses testsuite
directives to verify backend behavior instead of program output.

## Important APIs/Data Structures
The file is minimal; its main 'API' surface is the DejaGnu directive block and any target-specific
assembly patterns it requests.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector.

## Dependencies
Includes: "float16-1-2.h". Locally shared test dependencies resolve to
sources/gcc/gcc/testsuite/gcc.target/s390/float16-1-2.h. Build-time gating comes from directives
such as { dg-options "-O2" }; { dg-require-effective-target s390_mvx }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source. Shared local includes tie it to companion testcase
assets: sources/gcc/gcc/testsuite/gcc.target/s390/float16-1-2.h. `check-function-bodies` comments
couple source functions to regular-expression expectations over emitted assembly.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile { target float16 } }; { dg-options "-O2" }; { dg-
require-effective-target s390_mvx }; { dg-final { check-function-bodies "**" "" "" } }. Shared
helper coverage is pulled in via sources/gcc/gcc/testsuite/gcc.target/s390/float16-1-2.h.
