# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/c23-ucn-1.c

## Purpose
This test checks the baseline C23 treatment of the same low code-point UCN spellings that are diagnosed in the C17 pedantic and compatibility tests. Its purpose is to show that, in `-std=c23 -pedantic-errors`, these spellings are accepted without the invalid-UCN diagnostics required by the earlier-standard variants.

## Important APIs/Data Structures
The structure is the same probe matrix used in the C17 files: `dg-do compile`, `dg-options "-std=c23 -pedantic-errors"`, `#if` expressions containing `U'\u....'` and `U'\U........'`, and dummy declarations initializing UTF-32 string literals. No custom APIs or data structures are present; the declarations exist to force token parsing in ordinary source context.

## Control Flow
The file is purely compile-time and entirely linear. For code points `0x0000` through `0x0023`, it checks both short and long UCN spellings in a preprocessor expression and again in string literals. Unlike the C17 variants, there are no diagnostic annotations because successful silent acceptance is the expected result.

## Dependencies
Dependencies are limited to the GCC C23 front end, its preprocessor, and the DejaGnu compile harness. The file has no includes and no external source dependencies.

## Integration Points
This source is the positive baseline that gives meaning to the C17 compatibility tests. It ties standards-mode selection directly to the UCN validator and ensures the implementation's C23 behavior is actually different from strict C17 pedantic behavior.

## Risks
Because the expected result is silence, any newly introduced warning in C23 mode would fail the test. The broad repetition also means maintenance errors can create uneven coverage if one subset of probe lines is edited differently from the rest.

## Test/Build Signals
Passing behavior is a clean compile under `-std=c23 -pedantic-errors` with no `dg-error` or `dg-warning` expectations. Any diagnostic about invalid universal characters would indicate a regression in C23 mode handling.
