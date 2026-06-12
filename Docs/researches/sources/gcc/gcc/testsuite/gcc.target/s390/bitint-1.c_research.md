# Research: sources/gcc/gcc/testsuite/gcc.target/s390/bitint-1.c

## Purpose
This compile-only s390 test focuses on s390 _BitInt code generation and ABI and uses testsuite
directives to verify backend behavior instead of program output. The source drives the backend
through helper routines such as bitint5_zero_extend_call, bitint5_sign_extend_call,
bitint9_zero_extend_call, bitint9_sign_extend_call.

## Important APIs/Data Structures
Defined functions: bitint5_zero_extend_call, bitint5_sign_extend_call, bitint9_zero_extend_call,
bitint9_sign_extend_call, bitint17_zero_extend_call, bitint17_sign_extend_call,
bitint33_zero_extend_call, bitint33_sign_extend_call. Standalone declarations/prototypes:
static_assert, bitint5_zero_extend, bitint5_sign_extend, bitint9_zero_extend, bitint9_sign_extend,
bitint17_zero_extend.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 8 function(s), with prominent entry points
bitint5_zero_extend_call, bitint5_sign_extend_call, bitint9_zero_extend_call,
bitint9_sign_extend_call, bitint17_zero_extend_call.

## Dependencies
Build-time gating comes from directives such as { dg-options "-O2 -march=z9-109" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source. `check-function-bodies` comments couple source
functions to regular-expression expectations over emitted assembly.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile { target bitint } }; { dg-options "-O2 -march=z9-109" };
{ dg-final { check-function-bodies "**" "" "" } }.
