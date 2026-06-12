# Research: sources/gcc/gcc/testsuite/gcc.target/i386/movrs-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/movrs-1.c` is a compile-focused x86 backend regression for movrs 1. It uses DejaGnu directives and assembly expectations under options such as "-mmovrs -O2".

## Important APIs/Data Structures
- Defined functions: `movrs_test`.
- File-scope state or operands under test: `x1, x2, x3, x4, p1, p2, p3, p4`.

## Control Flow
The file is organized as isolated helper routines (`movrs_test`). Each routine encodes one operand shape or backend corner case, and 0 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Included headers: `<immintrin.h>`. Direct compile options: `"-mmovrs -O2"`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-mmovrs -O2"`.
- `dg-final` checks: 5 parsed directives, including 0 raw scans, 5 counted scans, 0 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `movrsb\[ \\t\]\+\\(%(?:r|e).x\\), %.l, movrsw\[ \\t\]\+\\(%(?:r|e).x\\), %.x, movrsl\[ \\t\]\+\\(%(?:r|e).x\\), %e.x, movrsq\[ \\t\]\+\\(%(?:r|e).x\\), %r.x, prefetchrst2\[ \\t\]`.
