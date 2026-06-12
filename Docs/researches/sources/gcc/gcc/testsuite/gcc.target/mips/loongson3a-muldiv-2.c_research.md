# Research: sources/gcc/gcc/testsuite/gcc.target/mips/loongson3a-muldiv-2.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, checking Loongson-specific instruction selection or intrinsics.

## Important APIs/Data Structures
Type aliases/data wrappers: `st`, `ut`. Defined functions: `smul`, `sdiv`, `umul`, `udiv`. Key file-scope objects or value carriers: `st`, `ut`.

## Control Flow
Control is split across a small helper set: `smul`, `sdiv`, `umul`, `udiv`.

## Dependencies
Harness dependencies: the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression. ISA-extension tests require matching toolchain support and target configuration; otherwise they may skip or fail for setup reasons rather than backend logic.

## Test/Build Signals
Option surface: `dg-options "-march=loongson3a -mgp64"`. Post-build checks: assembler count regexes, positive assembler regexes.
