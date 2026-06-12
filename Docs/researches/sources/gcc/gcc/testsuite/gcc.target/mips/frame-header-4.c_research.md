# Research: sources/gcc/gcc/testsuite/gcc.target/mips/frame-header-4.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, exercising a small, purpose-built code shape centered on `__attribute__`.

## Important APIs/Data Structures
Target-facing attributes or type annotations: `noinline`. Defined functions: `__attribute__`. Key file-scope objects or value carriers: `b`.

## Control Flow
The file is effectively a single-entry test centered on `__attribute__`.

## Dependencies
Harness dependencies: DejaGnu execution/compile mode selection, the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression.

## Test/Build Signals
Execution mode: `dg-do compile`. Option surface: `dg-options "-mframe-header-opt -mabi=32"`. Post-build checks: negative assembler regexes, positive assembler regexes.
