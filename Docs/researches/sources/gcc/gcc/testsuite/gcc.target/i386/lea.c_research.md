# Research: sources/gcc/gcc/testsuite/gcc.target/i386/lea.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/lea.c` is a compile-focused x86 backend regression for lea. It uses DejaGnu directives and assembly expectations under options such as "-O2 -march=pentiumpro".

## Important APIs/Data Structures
- Defined functions: `VTallocbuf`.
- Named data structures or aliases: `visbuf`.
- File-scope state or operands under test: `visbuf, allbuf`.

## Control Flow
The file is organized as isolated helper routines (`VTallocbuf`). Each routine encodes one operand shape or backend corner case, and 1 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Direct compile options: `"-O2 -march=pentiumpro"`. Effective-target prerequisites: `ia32`. Skip conditions: `"" { *-*-* } { "-march=*" } { "-march=pentiumpro" }`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -march=pentiumpro"`.
- `dg-require-effective-target`: `ia32`.
- `dg-skip-if`: `"" { *-*-* } { "-march=*" } { "-march=pentiumpro" }`.
- `dg-final` checks: 1 parsed directives, including 1 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `leal`.
