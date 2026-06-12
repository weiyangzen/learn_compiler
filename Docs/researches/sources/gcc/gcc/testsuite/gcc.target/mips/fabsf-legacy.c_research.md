# Research: sources/gcc/gcc/testsuite/gcc.target/mips/fabsf-legacy.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, exercising a small, purpose-built code shape centered on `fabsf_legacy`.

## Important APIs/Data Structures
Defined functions: `fabsf_legacy`.

## Control Flow
The core path calls target builtins directly, so the interesting behavior is builtin expansion rather than source-level algorithm complexity. The file is effectively a single-entry test centered on `fabsf_legacy`.

## Dependencies
Harness dependencies: DejaGnu execution/compile mode selection, the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression.

## Test/Build Signals
Execution mode: `dg-do compile`. Option surface: `dg-options "-mabs=legacy"`. Post-build checks: negative assembler regexes, positive assembler regexes.
