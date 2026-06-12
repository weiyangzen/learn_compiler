# Research: sources/gcc/gcc/testsuite/gcc.target/mips/inline-memcpy-5.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, checking block-move or memcpy expansion.

## Important APIs/Data Structures
Target-facing attributes or type annotations: `aligned(2`. Defined functions: `f1`. System/library headers: `string.h`.

## Control Flow
The file is effectively a single-entry test centered on `f1`.

## Dependencies
System/library dependencies: `string.h`. Harness dependencies: the exact `dg-options` backend configuration, assembler-output scanning, a functioning target C library.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression.

## Test/Build Signals
Option surface: `dg-options "-fno-common isa_rev<=5 -mabi=n32 (REQUIRES_STDLIB)"`. Post-build checks: assembler count regexes, negative assembler regexes, positive assembler regexes.
