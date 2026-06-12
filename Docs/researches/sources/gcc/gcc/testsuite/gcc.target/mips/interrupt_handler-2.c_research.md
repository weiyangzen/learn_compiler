# Research: sources/gcc/gcc/testsuite/gcc.target/mips/interrupt_handler-2.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, checking interrupt-related attributes, diagnostics, or prologue/epilogue generation.

## Important APIs/Data Structures
Target-facing attributes or type annotations: `interrupt, use_shadow_register_set`. Defined functions: `__attribute__`. Externally provided functions/symbols consumed here: `f`.

## Control Flow
The file is effectively a single-entry test centered on `__attribute__`.

## Dependencies
Harness dependencies: the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps. Extern declarations tie the file to linker-visible symbols or sibling translation units that complete the scenario.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression. Interrupt tests are tightly coupled to backend attribute semantics and prologue/epilogue conventions.

## Test/Build Signals
Option surface: `dg-options "-mips32r2 -msoft-float -g"`. Post-build checks: negative assembler regexes, positive assembler regexes.
