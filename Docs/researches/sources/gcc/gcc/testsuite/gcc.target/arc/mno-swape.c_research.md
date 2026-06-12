# Research: sources/gcc/gcc/testsuite/gcc.target/arc/mno-swape.c

## Purpose
Would also like to assemble and check that we get the expected "Error: bad instruction" assembler messages, but at the moment our testharness can't do that. In context, `sources/gcc/gcc/testsuite/gcc.target/arc/mno-swape.c` is a target-specific codegen test for the ARC GCC backend.

## Important APIs/Data Structures
- Defined functions: `f`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (f). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 0 assembly-related scans.

## Dependencies
Direct compile options: `"-mno-swape"`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-mno-swape"`.
- No `dg-final` assertions are embedded; the signal is successful compile or run completion.
