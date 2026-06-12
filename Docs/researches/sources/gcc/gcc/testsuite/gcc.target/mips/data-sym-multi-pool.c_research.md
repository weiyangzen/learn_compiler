# Research: sources/gcc/gcc/testsuite/gcc.target/mips/data-sym-multi-pool.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, exercising a small, purpose-built code shape centered on `foo`.

## Important APIs/Data Structures
Macros: `C`, `C4`, `C16`, `C64`, `C256`. Defined functions: `foo`. Key file-scope objects or value carriers: `return`.

## Control Flow
Conditional branches are present, often to force a target-specific compare/branch or bit-test sequence. The file is effectively a single-entry test centered on `foo`.

## Dependencies
Harness dependencies: DejaGnu execution/compile mode selection, the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression.

## Test/Build Signals
Execution mode: `dg-do compile`. Option surface: `dg-options "-mips16 -mcode-readable=yes -fno-tree-vrp -fno-tree-dominator-opts"`. Post-build checks: positive assembler regexes.
