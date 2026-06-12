# Research: sources/gcc/gcc/testsuite/gcc.target/i386/movti.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/movti.c` is a compile-focused x86 backend regression for movti. It uses DejaGnu directives and assembly expectations under options such as "-O -std=gnu99".

## Important APIs/Data Structures
- Defined functions: `test`.

## Control Flow
The file is organized as isolated helper routines (`test`). Each routine encodes one operand shape or backend corner case, and 0 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Direct compile options: `"-O -std=gnu99"`. Effective-target prerequisites: `dfp`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes. Negative assembly scans can break because of harmless aliases, renamed symbols, or equivalent instruction spellings.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O -std=gnu99"`.
- `dg-require-effective-target`: `dfp`.
- `dg-final` checks: 1 parsed directives, including 0 raw scans, 0 counted scans, 1 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `movabs`.
