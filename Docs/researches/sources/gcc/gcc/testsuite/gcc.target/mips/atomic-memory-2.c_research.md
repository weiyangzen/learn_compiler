# Research: sources/gcc/gcc/testsuite/gcc.target/mips/atomic-memory-2.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, checking atomic-memory lowering.

## Important APIs/Data Structures
Defined functions: `f`.

## Control Flow
The file is effectively a single-entry test centered on `f`.

## Dependencies
Harness dependencies: DejaGnu execution/compile mode selection, the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression.

## Test/Build Signals
Execution mode: `dg-do compile`. Option surface: `dg-options "isa>=2 -mabi=32"`. Post-build checks: negative assembler regexes, positive assembler regexes.
