# Research: sources/gcc/gcc/testsuite/gcc.target/mips/memcpy-1.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, checking block-move or memcpy expansion.

## Important APIs/Data Structures
Defined functions: `f1`, `f2`. Key file-scope objects or value carriers: `c`. System/library headers: `string.h`.

## Control Flow
Control is split across a small helper set: `f1`, `f2`.

## Dependencies
System/library dependencies: `string.h`. Harness dependencies: the exact `dg-options` backend configuration, assembler-output scanning, a functioning target C library.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression.

## Test/Build Signals
Option surface: `dg-options "-fno-common (REQUIRES_STDLIB)"`. Post-build checks: negative assembler regexes, positive assembler regexes.
