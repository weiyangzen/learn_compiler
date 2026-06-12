# Research: sources/gcc/gcc/testsuite/gcc.target/s390/builtin-array-arg-1.c

## Purpose
This compile-only s390 test focuses on s390 builtin array argument analysis and uses testsuite
directives to verify backend behavior instead of program output. The source drives the backend
through helper routines such as test_vec_insert_and_zero, test_vllezf, test_vec_xl.

## Important APIs/Data Structures
Defined functions: test_vec_insert_and_zero, test_vllezf, test_vec_xl. Standalone
declarations/prototypes: __builtin_s390_vec_insert_and_zero, __builtin_s390_vllezf,
__builtin_s390_vec_xl. File-scope state or declarations include unsigned int a[42]. Target or
libc/compiler builtins used here include __builtin_s390_vec_insert_and_zero, __builtin_s390_vec_xl,
__builtin_s390_vllezf. Attributes/annotations affecting codegen: __attribute__.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 3 function(s), with prominent entry points
test_vec_insert_and_zero, test_vllezf, test_vec_xl. Return statements appear 3 time(s), which is
typical for concise backend probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-O2 -march=z13 -mzarch" }. Successful
compilation also depends on the backend exposing the referenced builtin entry points and target
feature sets.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex. Backend builtin renaming or altered
expansion semantics would invalidate the intended coverage quickly.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-O2 -march=z13 -mzarch" }; { dg-final {
scan-assembler-times {\tlarl\t(%r1),.LANCHOR0\n\tvllezf\t%v24,0\(\1\)\n\tbr\t%r14} 2 } }; { dg-final
{ scan-assembler-times {\tlarl\t(%r1),.LANCHOR0\n\tvl\t%v24,4\(\1\)\n\tbr\t%r14} 1 } }.
