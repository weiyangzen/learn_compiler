# Research: sources/gcc/gcc/testsuite/gcc.target/i386/mmx-3.c

## Purpose
PR target/8870. In context, `sources/gcc/gcc/testsuite/gcc.target/i386/mmx-3.c` is an x86 GCC testsuite intrinsics case.

## Important APIs/Data Structures
- Defined functions: `cvtsi_v4hi, bar`.
- Named data structures or aliases: `i`.
- File-scope state or operands under test: `tmp`.

## Control Flow
The file is organized as isolated helper routines (`cvtsi_v4hi, bar`). Each routine encodes one operand shape or backend corner case, and 0 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Direct compile options: `"-O1 -mmmx -march=k8"`.

## Integration Points
The file integrates `<immintrin.h>` or sibling vector headers with x86 builtin expansion and final instruction selection in the backend.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O1 -mmmx -march=k8"`.
- No explicit `dg-final` assertions are embedded; success is compile or run completion under the harness.
