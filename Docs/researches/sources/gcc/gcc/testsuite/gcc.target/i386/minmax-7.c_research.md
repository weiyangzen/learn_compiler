# Research: sources/gcc/gcc/testsuite/gcc.target/i386/minmax-7.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/minmax-7.c` is a compile-focused x86 backend regression for minmax 7. It uses DejaGnu directives and assembly expectations under options such as "-O2 -march=haswell -mno-stackrealign".

## Important APIs/Data Structures
- Defined functions: `bar`.
- File-scope state or operands under test: `a1LoBin`.

## Control Flow
The file is organized as isolated helper routines (`bar`). Each routine encodes one operand shape or backend corner case, and 1 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Direct compile options: `"-O2 -march=haswell -mno-stackrealign"`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes. Negative assembly scans can break because of harmless aliases, renamed symbols, or equivalent instruction spellings.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -march=haswell -mno-stackrealign"`.
- `dg-final` checks: 2 parsed directives, including 1 raw scans, 0 counted scans, 1 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `rsp, pminsd`.
