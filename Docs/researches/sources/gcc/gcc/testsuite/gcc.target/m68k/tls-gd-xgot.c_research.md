# Research: sources/gcc/gcc/testsuite/gcc.target/m68k/tls-gd-xgot.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the m68k backend, verifying thread-local-storage lowering and relocation choice.

## Important APIs/Data Structures
Defined functions: `bar`.

## Control Flow
The file is effectively a single-entry test centered on `bar`.

## Dependencies
Harness dependencies: DejaGnu execution/compile mode selection, the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the m68k backend through target-specific options, attributes, or expected assembler patterns. The decisive integration point is DejaGnu post-processing of emitted assembler or dumps. Extern declarations tie the file to linker-visible symbols or sibling translation units that complete the test scenario.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression. TLS tests are sensitive to ABI mode, PIC mode, and relocation syntax.

## Test/Build Signals
Execution mode: `dg-do compile`. Option surface: `dg-options "-O2 -fpic -mxgot"`. Post-build checks: positive assembler regexes.
