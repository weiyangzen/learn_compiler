# Research: sources/gcc/gcc/testsuite/gcc.target/mips/extend-1.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, providing a minimal target-specific harness whose value comes from its directives and declarations.

## Important APIs/Data Structures
Macros: `TEST_CHAR`, `TEST_SHORT`, `TEST`.

## Control Flow
Control flow is intentionally minimal and mostly straight-line; the value of the file comes from the target options and the resulting emitted code rather than from complex source logic.

## Dependencies
Harness dependencies: the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression.

## Test/Build Signals
Option surface: `dg-options "-mgp64 forbid_cpu=octeon.*"`. Post-build checks: assembler count regexes, negative assembler regexes, positive assembler regexes.
