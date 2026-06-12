# Research: sources/gcc/gcc/testsuite/gcc.target/mips/fuse-caller-save-mips16.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, checking `-fipa-ra` caller-save fusion behavior; reusing local scaffolding from `sources/gcc/gcc/testsuite/gcc.target/mips/fuse-caller-save.h`.

## Important APIs/Data Structures
Macros: `ATTRIBUTE`. Shared local includes: `sources/gcc/gcc/testsuite/gcc.target/mips/fuse-caller-save.h`.

## Control Flow
Control flow is intentionally minimal and mostly straight-line; the value of the file comes from the target options and the resulting emitted code rather than from complex source logic.

## Dependencies
Local dependencies: `sources/gcc/gcc/testsuite/gcc.target/mips/fuse-caller-save.h`. Harness dependencies: DejaGnu execution/compile mode selection, the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. It is part of a local test family that shares scaffolding via `sources/gcc/gcc/testsuite/gcc.target/mips/fuse-caller-save.h`. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression. Shared local scaffolding means a change in one helper/header can invalidate a whole test family at once.

## Test/Build Signals
Execution mode: `dg-do compile`. Option surface: `dg-options "-fipa-ra (-mips16) addressing=absolute isa_rev=0"`. Post-build checks: assembler count regexes, negative assembler regexes, positive assembler regexes.
