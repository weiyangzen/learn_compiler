# Research: sources/gcc/gcc/testsuite/gcc.target/arc/tdelegitimize_addr.c

## Purpose
Check if delegitimize address returns correctly the un-obfuscated address. In context, `sources/gcc/gcc/testsuite/gcc.target/arc/tdelegitimize_addr.c` is a target-specific codegen test for the ARC GCC backend.

## Important APIs/Data Structures
- Defined functions: `fn1`.
- Named data structures or aliases: `tv_usec`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (fn1). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 0 assembly-related scans.

## Dependencies
Direct compile options: `"-mcpu=archs -g -O1 -fpic -mlra"`. Skip conditions: `"" { ! { clmcpu } }`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-mcpu=archs -g -O1 -fpic -mlra"`.
- `dg-skip-if`: `"" { ! { clmcpu } }`.
- No `dg-final` assertions are embedded; the signal is successful compile or run completion.
