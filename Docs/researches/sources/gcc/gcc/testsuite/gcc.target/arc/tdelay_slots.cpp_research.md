# Research: sources/gcc/gcc/testsuite/gcc.target/arc/tdelay_slots.cpp

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arc/tdelay_slots.cpp` is a compile-only ARC code-generation test for tdelay slots. It uses DejaGnu directives and assembly scans to pin down backend behavior under "-O2 -mcpu=em".

## Important APIs/Data Structures
- Defined functions: `eof, D, new`.
- Named data structures or aliases: `int_type, traits_type, struct A`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (eof, D, new). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 0 assembly-related scans.

## Dependencies
Direct compile options: `"-O2 -mcpu=em"`. Skip conditions: `"" { ! { clmcpu } }`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `assemble`.
- `dg-options`: `"-O2 -mcpu=em"`.
- `dg-skip-if`: `"" { ! { clmcpu } }`.
- No `dg-final` assertions are embedded; the signal is successful compile or run completion.
