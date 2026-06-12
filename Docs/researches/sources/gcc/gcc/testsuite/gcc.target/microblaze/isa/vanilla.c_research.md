# Research: sources/gcc/gcc/testsuite/gcc.target/microblaze/isa/vanilla.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MicroBlaze backend, exercising a minimal backend-specific source shape whose behavior is defined by its directives and emitted code.

## Important APIs/Data Structures
Defined functions: `test_mul`, `float_func`, `float_cmp_func`.

## Control Flow
Conditional branches are present, often to force a target-specific compare/branch or bit-test sequence. Control is split across a small helper set: `test_mul`, `float_func`, `float_cmp_func`.

## Dependencies
Harness dependencies: the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the MicroBlaze backend by selecting ISA/addressing modes and validating emitted instructions or sections. The decisive integration point is DejaGnu post-processing of emitted assembler or dumps.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression.

## Test/Build Signals
Option surface: `dg-options "-O3 -mcpu=v10.0"`. Post-build checks: negative assembler regexes, positive assembler regexes.
