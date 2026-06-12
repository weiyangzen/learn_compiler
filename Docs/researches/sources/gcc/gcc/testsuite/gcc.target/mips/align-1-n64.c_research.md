# Research: sources/gcc/gcc/testsuite/gcc.target/mips/align-1-n64.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, exercising a small, purpose-built code shape centered on `callee`.

## Important APIs/Data Structures
Target-facing attributes or type annotations: `aligned(64`. Defined functions: `callee`. Key file-scope objects or value carriers: `v`.

## Control Flow
The file is effectively a single-entry test centered on `callee`.

## Dependencies
Harness dependencies: the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression.

## Test/Build Signals
Option surface: `dg-options "-mabi=64"`. Post-build checks: positive assembler regexes.
