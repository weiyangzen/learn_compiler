# Research: sources/gcc/gcc/testsuite/gcc.target/i386/movbe-3.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/movbe-3.c` is a compile-focused x86 backend regression for movbe 3. It uses DejaGnu directives and assembly expectations under options such as "-O -mmovbe".

## Important APIs/Data Structures
- Defined functions: `get, set`.
- Named data structures or aliases: `struct __attribute__, struct S`.
- File-scope state or operands under test: `i`.
- GCC attributes that shape semantics: `scalar_storage_order("big-endian"`.

## Control Flow
The file is organized as isolated helper routines (`get, set`). Each routine encodes one operand shape or backend corner case, and 0 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Direct compile options: `"-O -mmovbe"`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes. Attribute-heavy cases depend on both frontend parsing and the backend honoring those attributes consistently.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O -mmovbe"`.
- `dg-final` checks: 1 parsed directives, including 0 raw scans, 1 counted scans, 0 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `movbel\[ \t\]`.
