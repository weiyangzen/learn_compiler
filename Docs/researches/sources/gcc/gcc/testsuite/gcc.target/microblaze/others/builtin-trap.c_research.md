# Research: sources/gcc/gcc/testsuite/gcc.target/microblaze/others/builtin-trap.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MicroBlaze backend, exercising a minimal backend-specific source shape whose behavior is defined by its directives and emitted code.

## Important APIs/Data Structures
Defined functions: `trap`.

## Control Flow
The source calls target builtins directly, so builtin expansion is the main backend surface. The file is effectively a single-entry test centered on `trap`.

## Dependencies
Harness dependencies: DejaGnu execution/compile mode selection, assembler-output scanning.

## Integration Points
The file integrates with the MicroBlaze backend by selecting ISA/addressing modes and validating emitted instructions or sections. The decisive integration point is DejaGnu post-processing of emitted assembler or dumps.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression.

## Test/Build Signals
Execution mode: `dg-do compile`. Post-build checks: positive assembler regexes.
