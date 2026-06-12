# Research: sources/gcc/gcc/testsuite/gcc.target/s390/arch13/popcount-1.c

## Purpose
This compile-only s390 test focuses on target builtin lowering and correctness and uses testsuite
directives to verify backend behavior instead of program output. The source drives the backend
through helper routines such as f1, f2, f3.

## Important APIs/Data Structures
Defined functions: f1, f2, f3. Standalone declarations/prototypes: __builtin_popcount,
__builtin_popcountl, __builtin_popcountll. File-scope state or declarations include unsigned int ui,
unsigned long ul, unsigned long long ull. Target or libc/compiler builtins used here include
__builtin_popcount, __builtin_popcountl, __builtin_popcountll.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 3 function(s), with prominent entry points f1,
f2, f3. Return statements appear 3 time(s), which is typical for concise backend probes.

## Dependencies
Successful compilation also depends on the backend exposing the referenced builtin entry points and
target feature sets.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex. Backend builtin renaming or altered
expansion semantics would invalidate the intended coverage quickly.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-final { scan-assembler-times "popcnt\t%r2,%r2,8"
3 } }.
