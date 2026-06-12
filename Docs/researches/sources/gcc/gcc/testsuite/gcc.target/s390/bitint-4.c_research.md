# Research: sources/gcc/gcc/testsuite/gcc.target/s390/bitint-4.c

## Purpose
This compile-only s390 test focuses on s390 _BitInt code generation and ABI and uses testsuite
directives to verify backend behavior instead of program output. The source drives the backend
through helper routines such as s_bitint5_call, s_bitint9_call, s_bitint17_call, s_bitint33_call.

## Important APIs/Data Structures
Defined functions: s_bitint5_call, s_bitint9_call, s_bitint17_call, s_bitint33_call. Standalone
declarations/prototypes: static_assert, s_bitint5, s_bitint9, s_bitint17, s_bitint33. File-scope
state or declarations include short a, char c, int a.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 4 function(s), with prominent entry points
s_bitint5_call, s_bitint9_call, s_bitint17_call, s_bitint33_call.

## Dependencies
Build-time gating comes from directives such as { dg-options "-march=z9-109 -O2" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source. `check-function-bodies` comments couple source
functions to regular-expression expectations over emitted assembly.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile { target bitint } }; { dg-options "-march=z9-109 -O2" };
{ dg-final { check-function-bodies "**" "" "" } }.
