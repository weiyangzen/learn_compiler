# Research: sources/gcc/gcc/testsuite/gcc.target/arc/pic-1.c

## Purpose
Tests how complex pic constant expressions are handled. In context, `sources/gcc/gcc/testsuite/gcc.target/arc/pic-1.c` is a target-specific codegen test for the ARC GCC backend.

## Important APIs/Data Structures
- Defined functions: `a`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (a). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 0 assembly-related scans.

## Dependencies
Direct compile options: `"-mno-sdata -w -Os -fpic"`. Skip conditions: `"PIC not available for ARC6xx" { arc6xx }`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `assemble`.
- `dg-options`: `"-mno-sdata -w -Os -fpic"`.
- `dg-skip-if`: `"PIC not available for ARC6xx" { arc6xx }`.
- No `dg-final` assertions are embedded; the signal is successful compile or run completion.
