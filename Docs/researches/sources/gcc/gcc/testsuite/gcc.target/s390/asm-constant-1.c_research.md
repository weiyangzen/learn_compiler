# Research: sources/gcc/gcc/testsuite/gcc.target/s390/asm-constant-1.c

## Purpose
This compile-only s390 test focuses on s390 inline-asm constant constraints and uses testsuite
directives to verify backend behavior instead of program output. The observed checks concentrate on
emitted or forbidden patterns such as target lp64.

## Important APIs/Data Structures
Defined functions: test. Standalone declarations/prototypes: __volatile__.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 1 function(s), with prominent entry points test.

## Dependencies
The file has no explicit includes; its primary dependency is the GCC testsuite harness and the named
target backend.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source. It also integrates with post-compilation assembler
scanning, where patterns like target lp64 serve as the observable contract.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex. Volatile objects or inline asm are
used to pin backend behavior, which increases sensitivity to calling convention and register
allocator changes.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-final { scan-assembler {# 127 127 128 128 32767
32767 32768 32768 2147483647 2147483647 -2147483648 -2147483648} { target { ! lp64 } } } }; { dg-
final { scan-assembler {# 127 127 128 128 32767 32767 32768 32768 2147483647 2147483647 2147483648
2147483648 9223372036854775807 9223372036854775807 -9223372036854775808 -9223372036854775808} {
target lp64 } } }.
