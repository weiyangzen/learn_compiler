# Research: sources/gcc/gcc/testsuite/gcc.target/mips/cfgcleanup-jalr3.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, exercising a small, purpose-built code shape centered on `foo`.

## Important APIs/Data Structures
Defined functions: `foo`, `bar`, `test`. Key file-scope objects or value carriers: `res`.

## Control Flow
Control is split across a small helper set: `foo`, `bar`, `test`.

## Dependencies
Harness dependencies: DejaGnu execution/compile mode selection, the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression.

## Test/Build Signals
Execution mode: `dg-do compile`. Option surface: `dg-options "-mabicalls -fpic -mno-mips16 -mno-micromips -fno-inline -fipa-ra -mcompact-branches=never"`. Post-build checks: negative assembler regexes, positive assembler regexes.
