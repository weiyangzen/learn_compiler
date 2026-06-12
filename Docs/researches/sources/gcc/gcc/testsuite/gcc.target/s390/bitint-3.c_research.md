# Research: sources/gcc/gcc/testsuite/gcc.target/s390/bitint-3.c

## Purpose
This compile-only s390 test focuses on s390 _BitInt code generation and ABI and uses testsuite
directives to verify backend behavior instead of program output. The source drives the backend
through helper routines such as bitint5_zero_extend_call, bitint5_sign_extend_call,
bitint9_zero_extend_call, bitint9_sign_extend_call.

## Important APIs/Data Structures
Defined functions: bitint5_zero_extend_call, bitint5_sign_extend_call, bitint9_zero_extend_call,
bitint9_sign_extend_call, bitint17_zero_extend_call, bitint17_sign_extend_call. Standalone
declarations/prototypes: bitint5_zero_extend, bitint5_sign_extend, bitint9_zero_extend,
bitint9_sign_extend, bitint17_zero_extend, bitint17_sign_extend.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 6 function(s), with prominent entry points
bitint5_zero_extend_call, bitint5_sign_extend_call, bitint9_zero_extend_call,
bitint9_sign_extend_call, bitint17_zero_extend_call.

## Dependencies
Build-time gating comes from directives such as { dg-options "-march=z9-109 -fdump-rtl-expand" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
Compile-only coverage can miss runtime miscompiles or ABI breakage if assembly shape still matches
the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile { target bitint } }; { dg-options "-march=z9-109 -fdump-
rtl-expand" }; { dg-final { scan-rtl-dump-times "zero_extend:DI.*reg:QI" 1 "expand" } }; { dg-final
{ scan-rtl-dump-times "sign_extend:DI.*reg:QI" 1 "expand" } }; { dg-final { scan-rtl-dump-times
"zero_extend:DI.*reg:HI" 1 "expand" } }; { dg-final { scan-rtl-dump-times "sign_extend:DI.*reg:HI" 1
"expand" } }; { dg-final { scan-rtl-dump-times "zero_extend:DI.*reg:SI" 1 "expand" } }; { dg-final {
scan-rtl-dump-times "sign_extend:DI.*reg:SI" 1 "expand" } }.
