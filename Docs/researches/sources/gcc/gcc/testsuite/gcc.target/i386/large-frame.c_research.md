# Research: sources/gcc/gcc/testsuite/gcc.target/i386/large-frame.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/large-frame.c` is a compile-focused x86 backend regression for large frame. It uses DejaGnu directives and assembly expectations under options such as none.

## Important APIs/Data Structures
- Defined functions: `func`.
- Referenced external entry points: `dump`.
- File-scope state or operands under test: `bigbuf`.

## Control Flow
The file is organized as isolated helper routines (`func`). Each routine encodes one operand shape or backend corner case, and 1 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Effective-target prerequisites: `lp64`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-require-effective-target`: `lp64`.
- `dg-final` checks: 1 parsed directives, including 1 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `-429496`.
