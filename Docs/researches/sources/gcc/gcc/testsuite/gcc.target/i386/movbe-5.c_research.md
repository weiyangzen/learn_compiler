# Research: sources/gcc/gcc/testsuite/gcc.target/i386/movbe-5.c

## Purpose
PR tree-optimization/78821. In context, `sources/gcc/gcc/testsuite/gcc.target/i386/movbe-5.c` is an x86 GCC testsuite codegen case.

## Important APIs/Data Structures
- Defined functions: `foo, bar`.
- File-scope state or operands under test: `a`.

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
- `dg-final` checks: 1 parsed directives, including 0 raw scans, 1 counted scans, 0 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `movbew\[ \t\]`.
