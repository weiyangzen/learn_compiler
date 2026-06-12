# Research: sources/gcc/gcc/testsuite/gcc.target/m68k/mulsi_highpart.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the m68k backend, exercising a minimal backend-specific source shape whose behavior is defined by its directives and emitted code.

## Important APIs/Data Structures
Defined functions: `cmp`.

## Control Flow
The file is effectively a single-entry test centered on `cmp`.

## Dependencies
Harness dependencies: DejaGnu execution/compile mode selection, the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the m68k backend through target-specific options, attributes, or expected assembler patterns. The decisive integration point is DejaGnu post-processing of emitted assembler or dumps.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression.

## Test/Build Signals
Execution mode: `dg-do compile`. Option surface: `dg-options "-O2 -m68020"`. Post-build checks: positive assembler regexes.
