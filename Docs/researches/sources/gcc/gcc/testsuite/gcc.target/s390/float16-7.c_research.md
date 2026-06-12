# Research: sources/gcc/gcc/testsuite/gcc.target/s390/float16-7.c

## Purpose
This compile-only s390 test focuses on s390 _Float16 ABI and code generation and uses testsuite
directives to verify backend behavior instead of program output. The source drives the backend
through helper routines such as test_asm_constant_zero_via_f, test_asm_constant_zero_via_v,
test_asm_constant_via_f, test_asm_constant_via_v.

## Important APIs/Data Structures
Defined functions: test_asm_constant_zero_via_f, test_asm_constant_zero_via_v,
test_asm_constant_via_f, test_asm_constant_via_v, test_asm_in_float16_via_f,
test_asm_in_float16_via_v, test_asm_in_float16_via_r, test_asm_in_ushort_via_f. Standalone
declarations/prototypes: __volatile__. File-scope state or declarations include _Float16 x, unsigned
short x.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 14 function(s), with prominent entry points
test_asm_constant_zero_via_f, test_asm_constant_zero_via_v, test_asm_constant_via_f,
test_asm_constant_via_v, test_asm_in_float16_via_f. Return statements appear 5 time(s), which is
typical for concise backend probes.

## Dependencies
Build-time gating comes from directives such as { dg-require-effective-target s390_mvx }; { dg-
options "-O2" }.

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
DejaGnu directives present: { dg-do compile { target float16 } }; { dg-require-effective-target
s390_mvx }; { dg-options "-O2" }; { dg-final { check-function-bodies "**" "" "" } }.
