# Research: sources/gcc/gcc/testsuite/gcc.target/i386/movbe-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/movbe-2.c` is a compile-focused x86 backend regression for movbe 2. It uses DejaGnu directives and assembly expectations under options such as "-O2 -mmovbe".

## Important APIs/Data Structures
- Defined functions: `foo, bar`.
- GCC builtins used directly: `__builtin_bswap64`.

## Control Flow
The file is organized as isolated helper routines (`foo, bar`). Each routine encodes one operand shape or backend corner case, and 0 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Direct compile options: `"-O2 -mmovbe"`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -mmovbe"`.
- `dg-final` checks: 2 parsed directives, including 0 raw scans, 2 counted scans, 0 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `movbel\[ \t\], movbeq\[ \t\]`.
