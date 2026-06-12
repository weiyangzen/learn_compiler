# Research: sources/gcc/gcc/testsuite/gcc.target/microblaze/others/sdata_var6.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MicroBlaze backend, exercising a minimal backend-specific source shape whose behavior is defined by its directives and emitted code.

## Important APIs/Data Structures
Defined functions: `testfunc`.

## Control Flow
The file is effectively a single-entry test centered on `testfunc`.

## Dependencies
Harness dependencies: the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the MicroBlaze backend by selecting ISA/addressing modes and validating emitted instructions or sections. The decisive integration point is DejaGnu post-processing of emitted assembler or dumps. Extern declarations tie the file to linker-visible symbols or sibling translation units that complete the test scenario.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression.

## Test/Build Signals
Option surface: `dg-options "-mxl-gp-opt -G 16 -fno-pic"`. Post-build checks: positive assembler regexes.
