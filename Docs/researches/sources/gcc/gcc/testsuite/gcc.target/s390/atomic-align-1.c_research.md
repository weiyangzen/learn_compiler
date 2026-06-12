# Research: sources/gcc/gcc/testsuite/gcc.target/s390/atomic-align-1.c

## Purpose
This compile-only s390 test focuses on s390 atomic alignment handling and uses testsuite directives
to verify backend behavior instead of program output.

## Important APIs/Data Structures
File-scope state or declarations include _Atomic char var_char, _Atomic short var_short, _Atomic int
var_int, _Atomic long var_long.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector.

## Dependencies
Build-time gating comes from directives such as { dg-options "-std=c11" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile { target int128 } }; { dg-options "-std=c11" }; { dg-
final { scan-assembler-times {\.align\t2} 2 } }; { dg-final { scan-assembler-times {\.align\t4} 2 }
}; { dg-final { scan-assembler-times {\.align\t8} 3 } }; { dg-final { scan-assembler-times
{\.align\t16} 2 } }.
