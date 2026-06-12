# Research: sources/gcc/gcc/testsuite/gcc.target/microblaze/isa/fsqrt.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MicroBlaze backend, exercising a minimal backend-specific source shape whose behavior is defined by its directives and emitted code.

## Important APIs/Data Structures
Defined functions: `sqrt_func`. System/library headers: `math.h`.

## Control Flow
The file is effectively a single-entry test centered on `sqrt_func`.

## Dependencies
System/library dependencies: `math.h`. Harness dependencies: the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the MicroBlaze backend by selecting ISA/addressing modes and validating emitted instructions or sections. The decisive integration point is DejaGnu post-processing of emitted assembler or dumps.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression.

## Test/Build Signals
Option surface: `dg-options "-O3 -mcpu=v10.0 -mhard-float -mxl-float-sqrt"`. Post-build checks: positive assembler regexes.
