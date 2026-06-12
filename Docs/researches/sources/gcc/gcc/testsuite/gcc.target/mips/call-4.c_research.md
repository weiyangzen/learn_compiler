# Research: sources/gcc/gcc/testsuite/gcc.target/mips/call-4.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, checking call expansion, PIC call relocations, or tail-call lowering.

## Important APIs/Data Structures
Defined functions: `f`. Externally provided functions/symbols consumed here: `g`.

## Control Flow
A `while` loop appears, which adds explicit loop-control lowering to the exercised code. The file is effectively a single-entry test centered on `f`.

## Dependencies
Harness dependencies: the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps. Extern declarations tie the file to linker-visible symbols or sibling translation units that complete the scenario.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression.

## Test/Build Signals
Option surface: `dg-options "-mno-micromips -mrelax-pic-calls"`. Post-build checks: positive assembler regexes.
