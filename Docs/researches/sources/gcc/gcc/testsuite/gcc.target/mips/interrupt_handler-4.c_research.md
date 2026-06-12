# Research: sources/gcc/gcc/testsuite/gcc.target/mips/interrupt_handler-4.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, checking interrupt-related attributes, diagnostics, or prologue/epilogue generation.

## Important APIs/Data Structures
Target-facing attributes or type annotations: `interrupt("eic"`; `interrupt("vector=sw0"`; `interrupt("vector=sw1"`; `interrupt("vector=hw0"`; `interrupt("vector=hw1"`; `interrupt("vector=hw2"`. Defined functions: `__attribute__`.

## Control Flow
The file is effectively a single-entry test centered on `__attribute__`.

## Dependencies
Harness dependencies: DejaGnu execution/compile mode selection, the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression. Interrupt tests are tightly coupled to backend attribute semantics and prologue/epilogue conventions.

## Test/Build Signals
Execution mode: `dg-do compile`. Option surface: `dg-options "isa_rev>=2"`. Post-build checks: assembler count regexes, negative assembler regexes, positive assembler regexes.
