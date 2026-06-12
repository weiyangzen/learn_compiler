# Research: sources/gcc/gcc/testsuite/gcc.target/i386/movdi-rex64.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/movdi-rex64.c` is a compile-focused x86 backend regression for movdi rex64. It uses DejaGnu directives and assembly expectations under options such as "-fPIE".

## Important APIs/Data Structures
- Defined functions: `error_message`.

## Control Flow
The file is organized as isolated helper routines (`error_message`). Each routine encodes one operand shape or backend corner case, and 0 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Direct compile options: `"-fPIE"`. Effective-target prerequisites: `pie`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-fPIE"`.
- `dg-require-effective-target`: `pie`.
- No explicit `dg-final` assertions are embedded; success is compile or run completion under the harness.
