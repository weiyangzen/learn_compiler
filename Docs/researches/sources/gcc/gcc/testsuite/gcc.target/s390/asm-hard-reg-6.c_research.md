# Research: sources/gcc/gcc/testsuite/gcc.target/s390/asm-hard-reg-6.c

## Purpose
This negative compile-only s390 test validates diagnostics around s390 hard-register inline-asm
constraints; success means GCC rejects the translation unit with the expected error. The source
drives the backend through helper routines such as test.

## Important APIs/Data Structures
Defined functions: test. Standalone declarations/prototypes: __volatile__. File-scope state or
declarations include int a, b, c, d, e, f, g, h, i, j, k, l, m, n, o, p, float a, b, c, d, e, f, g,
h, i, j, k, l, m, n, o, p, q.

## Control Flow
Compilation is expected to stop before execution, so any control flow only exists to trigger the
targeted parser, semantic, or backend path. The translation unit defines 1 function(s), with
prominent entry points test.

## Dependencies
Build-time gating comes from directives such as { dg-options "-O2" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
Volatile objects or inline asm are used to pin backend behavior, which increases sensitivity to
calling convention and register allocator changes.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-O2" }; __asm__ __volatile__ ("%0 %1 %2
%3 %4 %5 %6 %7 %8 %9 %10 %11 %12 %13 %14 %15" /* { dg-error "'asm' operand has impossible
constraints or there are not enough registers" }; __asm__ __volatile__ ("%0 %1 %2 %3 %4 %5 %6 %7 %8
%9 %10 %11 %12 %13 %14 %15" /* { dg-error "'asm' operand has impossible constraints or there are not
enough registers" }; __asm__ __volatile__ ("%0 %1 %2 %3 %4 %5 %6 %7 %8 %9 %10 %11 %12 %13 %14 %15
%16" /* { dg-error "'asm' operand has impossible constraints or there are not enough registers" };
__asm__ __volatile__ ("%0 %1 %2 %3 %4 %5 %6 %7 %8 %9 %10 %11 %12 %13 %14 %15 %16" /* { dg-error
"'asm' operand has impossible constraints or there are not enough registers" }. Expected diagnostics
are part of the pass criterion, making message stability relevant.
