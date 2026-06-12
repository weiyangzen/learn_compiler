# Research: sources/gcc/gcc/testsuite/gcc.target/i386/movq.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/movq.c` is a compile-focused x86 backend regression for movq. It uses DejaGnu directives and assembly expectations under options such as "-Os -march=pentium4 -mtune=prescott".

## Important APIs/Data Structures
- Defined functions: `bar`.
- File-scope state or operands under test: `x`.

## Control Flow
The file is organized as isolated helper routines (`bar`). Each routine encodes one operand shape or backend corner case, and 1 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Direct compile options: `"-Os -march=pentium4 -mtune=prescott"`. Effective-target prerequisites: `ia32`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-Os -march=pentium4 -mtune=prescott"`.
- `dg-require-effective-target`: `ia32`.
- `dg-final` checks: 1 parsed directives, including 1 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `movz`.
