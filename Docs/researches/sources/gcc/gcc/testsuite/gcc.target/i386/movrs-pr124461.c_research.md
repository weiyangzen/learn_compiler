# Research: sources/gcc/gcc/testsuite/gcc.target/i386/movrs-pr124461.c

## Purpose
PR target/124461. In context, `sources/gcc/gcc/testsuite/gcc.target/i386/movrs-pr124461.c` is an x86 GCC testsuite codegen case.

## Important APIs/Data Structures
- Defined functions: `foo, bar`.

## Control Flow
The file is organized as isolated helper routines (`foo, bar`). Each routine encodes one operand shape or backend corner case, and 2 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Included headers: `<x86intrin.h>`. Direct compile options: `"-O2 -mmovrs -masm=intel"`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -mmovrs -masm=intel"`.
- `dg-final` checks: 2 parsed directives, including 2 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `\tmovrs\teax, DWORD PTR \\\[\[er]di\\\], \tmovrs\trax, QWORD PTR \\\[\[er]di\\\]`.
