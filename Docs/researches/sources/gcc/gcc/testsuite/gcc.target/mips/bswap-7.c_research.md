# Research: sources/gcc/gcc/testsuite/gcc.target/mips/bswap-7.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, checking byte-swap idiom recognition.

## Important APIs/Data Structures
Defined functions: `foo`.

## Control Flow
The core path calls target builtins directly, so the interesting behavior is builtin expansion rather than source-level algorithm complexity. The file is effectively a single-entry test centered on `foo`.

## Dependencies
Harness dependencies: the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression.

## Test/Build Signals
Option surface: `dg-options "-march=allegrex"`. Post-build checks: positive assembler regexes.
