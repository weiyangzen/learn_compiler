# Research: sources/gcc/gcc/testsuite/gcc.target/mips/code-readable-attr-2.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, checking `code_readable` attribute lowering and constant materialization.

## Important APIs/Data Structures
Target-facing attributes or type annotations: `code_readable ("pcrel"`. Defined functions: `__attribute__`. Key file-scope objects or value carriers: `x1`, `x2`, `x3`, `x4`, `x5`, `x6`, `x7`, `x8`, `x9`, `x10`, `x11`, `x`.

## Control Flow
A `switch` statement is present, so jump-table or case-dispatch lowering is part of the exercised path. The file is effectively a single-entry test centered on `__attribute__`.

## Dependencies
Harness dependencies: the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps. Extern declarations tie the file to linker-visible symbols or sibling translation units that complete the scenario.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression.

## Test/Build Signals
Option surface: `dg-options "(-mips16) -mgp32 addressing=absolute"`. Post-build checks: negative assembler regexes, positive assembler regexes.
