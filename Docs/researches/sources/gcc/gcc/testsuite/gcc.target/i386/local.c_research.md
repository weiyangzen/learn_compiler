# Research: sources/gcc/gcc/testsuite/gcc.target/i386/local.c

## Purpose
Verify that local calling convention is used. In context, `sources/gcc/gcc/testsuite/gcc.target/i386/local.c` is an x86 GCC testsuite codegen case.

## Important APIs/Data Structures
- Defined functions: `m, t`.

## Control Flow
The file is organized as isolated helper routines (`m, t`). Each routine encodes one operand shape or backend corner case, and 2 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Direct compile options: `"-O2 -funit-at-a-time"`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -funit-at-a-time"`.
- `dg-final` checks: 2 parsed directives, including 2 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `magic\[^\\n\]*eax, magic\[^\\n\]*(edi|ecx)`.
