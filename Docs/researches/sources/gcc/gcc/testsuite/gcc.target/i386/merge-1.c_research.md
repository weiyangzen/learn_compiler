# Research: sources/gcc/gcc/testsuite/gcc.target/i386/merge-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/merge-1.c` is an intrinsic or SIMD codegen test for merge 1. It focuses on whether GCC maps builtin/vector operations onto the intended x86 instruction forms.

## Important APIs/Data Structures
- Defined functions: `f, g`.
- x86 intrinsic surface: `_mm_move_sd`.
- File-scope state or operands under test: `t, u`.

## Control Flow
The file is organized as isolated helper routines (`f, g`). Each routine encodes one operand shape or backend corner case, and 0 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Included headers: `<x86intrin.h>`. Direct compile options: `"-O1 -msse2 -mno-sse4"`.

## Integration Points
The file integrates `<immintrin.h>` or sibling vector headers with x86 builtin expansion and final instruction selection in the backend. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O1 -msse2 -mno-sse4"`.
- `dg-final` checks: 1 parsed directives, including 0 raw scans, 1 counted scans, 0 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `movsd`.
