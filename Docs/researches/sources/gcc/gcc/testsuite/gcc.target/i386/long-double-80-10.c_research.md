# Research: sources/gcc/gcc/testsuite/gcc.target/i386/long-double-80-10.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/long-double-80-10.c` probes x86 long-double mode handling for long double 80 10, typically ensuring that backend and frontend decisions track the configured 64-, 80-, or 128-bit format.

## Important APIs/Data Structures
- Defined functions: `foo`.

## Control Flow
The file is organized as isolated helper routines (`foo`). Each routine encodes one operand shape or backend corner case, and 1 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Direct compile options: `"-O2 -mlong-double-128 -mlong-double-64 -mlong-double-80"`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes. Negative assembly scans can break because of harmless aliases, renamed symbols, or equivalent instruction spellings.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -mlong-double-128 -mlong-double-64 -mlong-double-80"`.
- `dg-final` checks: 2 parsed directives, including 1 raw scans, 0 counted scans, 1 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `fldt, call\[\\t \]*_?__multf3`.
