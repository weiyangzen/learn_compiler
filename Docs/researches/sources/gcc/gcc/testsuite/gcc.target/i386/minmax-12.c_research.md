# Research: sources/gcc/gcc/testsuite/gcc.target/i386/minmax-12.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/minmax-12.c` is a compile-focused x86 backend regression for minmax 12. It uses DejaGnu directives and assembly expectations under options such as "-O2 -march=i386 -mtune=generic".

## Important APIs/Data Structures
- Defined functions: `foo, bar`.
- Preprocessor macros: `min`.

## Control Flow
The file is organized as isolated helper routines (`foo, bar`). Each routine encodes one operand shape or backend corner case, and 2 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Direct compile options: `"-O2 -march=i386 -mtune=generic"`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -march=i386 -mtune=generic"`.
- `dg-final` checks: 2 parsed directives, including 2 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `cltd, sarb`.
