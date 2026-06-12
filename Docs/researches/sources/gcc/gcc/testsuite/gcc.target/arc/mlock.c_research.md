# Research: sources/gcc/gcc/testsuite/gcc.target/arc/mlock.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arc/mlock.c` is a compile-only ARC code-generation test for mlock. It uses DejaGnu directives and assembly scans to pin down backend behavior under "-mlock".

## Important APIs/Data Structures
- Defined functions: `f`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (f). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 0 assembly-related scans.

## Dependencies
Direct compile options: `"-mlock"`. Skip conditions: `"" { arc6xx }`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `assemble`.
- `dg-options`: `"-mlock"`.
- `dg-skip-if`: `"" { arc6xx }`.
- No `dg-final` assertions are embedded; the signal is successful compile or run completion.
