# Research: sources/gcc/gcc/testsuite/gcc.target/s390/aligned-1.c

## Purpose
This compile-only s390 test focuses on s390 alignment-sensitive accesses and uses testsuite
directives to verify backend behavior instead of program output. The source drives the backend
through helper routines such as foo.

## Important APIs/Data Structures
Defined functions: foo. File-scope state or declarations include extern unsigned char extern_char,
unsigned char normal_char, extern unsigned int extern_int, unsigned int normal_int.
Attributes/annotations affecting codegen: __attribute__.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 1 function(s), with prominent entry points foo.
Return statements appear 7 time(s), which is typical for concise backend probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-O3 -march=z900 -fno-section-anchors"
}.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-O3 -march=z900 -fno-section-anchors"
}; { dg-final { scan-assembler-times "larl\t%r\[0-9\]*,extern_char\n" 1 } }; { dg-final { scan-
assembler-times "larl\t%r\[0-9\]*,extern_explicitly_aligned_char\n" 1 } }; { dg-final { scan-
assembler-times "larl\t%r\[0-9\]*,extern_explicitly_unaligned_char\n" 0 } }; { dg-final { scan-
assembler-times "larl\t%r\[0-9\]*,extern_weak_char\n" 1 } }; { dg-final { scan-assembler-times
"larl\t%r\[0-9\]*,extern_explicitly_aligned_weak_char\n" 1 } }; { dg-final { scan-assembler-times
"larl\t%r\[0-9\]*,extern_explicitly_unaligned_weak_char\n" 0 } }.
