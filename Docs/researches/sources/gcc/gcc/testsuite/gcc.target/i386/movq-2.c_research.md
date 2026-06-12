# Research: sources/gcc/gcc/testsuite/gcc.target/i386/movq-2.c

## Purpose
PR target/25199. In context, `sources/gcc/gcc/testsuite/gcc.target/i386/movq-2.c` is an x86 GCC testsuite codegen case.

## Important APIs/Data Structures
- Defined functions: `foo`.
- Named data structures or aliases: `struct S`.
- File-scope state or operands under test: `p, c, d`.

## Control Flow
The file is organized as isolated helper routines (`foo`). Each routine encodes one operand shape or backend corner case, and 2 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Direct compile options: `"-Os -mtune=pentium4"`. Effective-target prerequisites: `ia32`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes. Negative assembly scans can break because of harmless aliases, renamed symbols, or equivalent instruction spellings.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-Os -mtune=pentium4"`.
- `dg-require-effective-target`: `ia32`.
- `dg-final` checks: 3 parsed directives, including 2 raw scans, 0 counted scans, 1 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `movl\[ \t\]*123, movzbl\[ \t\]*123, mov(zb)?l\[ \t\]*120`.
