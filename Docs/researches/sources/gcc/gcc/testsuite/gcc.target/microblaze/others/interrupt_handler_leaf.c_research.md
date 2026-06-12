# Research: sources/gcc/gcc/testsuite/gcc.target/microblaze/others/interrupt_handler_leaf.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MicroBlaze backend, checking interrupt-related attributes, diagnostics, or handler code generation.

## Important APIs/Data Structures
Target-facing attributes or type annotations: `interrupt_handler`. Defined functions: `leaf_func`.

## Control Flow
The file is effectively a single-entry test centered on `leaf_func`.

## Dependencies
Harness dependencies: assembler-output scanning.

## Integration Points
The file integrates with the MicroBlaze backend by selecting ISA/addressing modes and validating emitted instructions or sections. The decisive integration point is DejaGnu post-processing of emitted assembler or dumps.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression. Interrupt tests are tightly coupled to backend attribute semantics and prologue/epilogue conventions.

## Test/Build Signals
Post-build checks: negative assembler regexes, positive assembler regexes.
