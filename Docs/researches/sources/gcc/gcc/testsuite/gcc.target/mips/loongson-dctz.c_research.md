# Research: sources/gcc/gcc/testsuite/gcc.target/mips/loongson-dctz.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, checking Loongson-specific instruction selection or intrinsics.

## Important APIs/Data Structures
Defined functions: `foo`.

## Control Flow
The core path calls target builtins directly, so the interesting behavior is builtin expansion rather than source-level algorithm complexity. The file is effectively a single-entry test centered on `foo`.

## Dependencies
Harness dependencies: DejaGnu execution/compile mode selection, the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression. ISA-extension tests require matching toolchain support and target configuration; otherwise they may skip or fail for setup reasons rather than backend logic.

## Test/Build Signals
Execution mode: `dg-do compile`. Option surface: `dg-options "-mloongson-ext2"`. Post-build checks: positive assembler regexes.
