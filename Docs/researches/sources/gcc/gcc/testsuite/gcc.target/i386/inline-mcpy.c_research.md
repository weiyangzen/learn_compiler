# Research: sources/gcc/gcc/testsuite/gcc.target/i386/inline-mcpy.c

## Purpose
Test if we inline memcpy even with -Os, when the user requested it. In context, `sources/gcc/gcc/testsuite/gcc.target/i386/inline-mcpy.c` is an x86 GCC testsuite codegen case.

## Important APIs/Data Structures
- Defined functions: `f`.
- File-scope state or operands under test: `ram_split`.

## Control Flow
The file is organized as isolated helper routines (`f`). Each routine encodes one operand shape or backend corner case, and 1 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Direct compile options: `"-Os -minline-all-stringops"`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes. Negative assembly scans can break because of harmless aliases, renamed symbols, or equivalent instruction spellings.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-Os -minline-all-stringops"`.
- `dg-final` checks: 1 parsed directives, including 1 raw scans, 0 counted scans, 1 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `memcpy`.
