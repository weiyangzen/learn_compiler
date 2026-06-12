# Research: sources/gcc/gcc/testsuite/gcc.target/arc/pmpyd.c

## Purpose
This example is found during big-endian build. The compiler is matching mpydu.hi r12,r13,r3 as a predicated instruction, which is incorrect. The error is due to different predicates between the output operand and the first operand of the instruction. In context, `sources/gcc/gcc/testsuite/gcc.target/arc/pmpyd.c` is a target-specific codegen test for the ARC GCC backend.

## Important APIs/Data Structures
- Defined functions: `test`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (test). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 0 assembly-related scans.

## Dependencies
Direct compile options: `"-mcpu=hs38 -Os -EB"`. Skip conditions: `"" { ! { clmcpu } }`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `assemble`.
- `dg-options`: `"-mcpu=hs38 -Os -EB"`.
- `dg-skip-if`: `"" { ! { clmcpu } }`.
- No `dg-final` assertions are embedded; the signal is successful compile or run completion.
