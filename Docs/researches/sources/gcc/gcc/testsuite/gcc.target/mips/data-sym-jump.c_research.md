# Research: sources/gcc/gcc/testsuite/gcc.target/mips/data-sym-jump.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, exercising a small, purpose-built code shape centered on `frob`.

## Important APIs/Data Structures
Defined functions: `frob`. Key file-scope objects or value carriers: `return`, `break`, `i`.

## Control Flow
A `switch` statement is present, so jump-table or case-dispatch lowering is part of the exercised path. The core path calls target builtins directly, so the interesting behavior is builtin expansion rather than source-level algorithm complexity. The file is effectively a single-entry test centered on `frob`.

## Dependencies
Harness dependencies: DejaGnu execution/compile mode selection, the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression.

## Test/Build Signals
Execution mode: `dg-do compile`. Option surface: `dg-options "-mips16 -mcode-readable=yes"`. Post-build checks: positive assembler regexes.
