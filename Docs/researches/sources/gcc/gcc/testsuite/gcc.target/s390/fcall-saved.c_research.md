# Research: sources/gcc/gcc/testsuite/gcc.target/s390/fcall-saved.c

## Purpose
This compile-only s390 test focuses on s390 call sequence and symbol reference lowering and uses
testsuite directives to verify backend behavior instead of program output. The source drives the
backend through helper routines such as test.

## Important APIs/Data Structures
Defined functions: test. Standalone declarations/prototypes: volatile.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 1 function(s), with prominent entry points test.

## Dependencies
Build-time gating comes from directives such as { dg-options "-O3 -mzarch -fcall-saved-r4" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex. Volatile objects or inline asm are
used to pin backend behavior, which increases sensitivity to calling convention and register
allocator changes.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-O3 -mzarch -fcall-saved-r4" }; { dg-
final { scan-assembler-times "\tstg\t" 1 { target { lp64 } } } }; { dg-final { scan-assembler-times
"\tlg\t" 1 { target { lp64 } } } }; { dg-final { scan-assembler-times "\tst\t" 1 { target { ! lp64 }
} } }; { dg-final { scan-assembler-times "\tl\t" 1 { target { ! lp64 } } } }.
