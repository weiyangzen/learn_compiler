# Research: sources/gcc/gcc/testsuite/gcc.target/mips/fpr-moves-2.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, exercising a small, purpose-built code shape centered on `foo`.

## Important APIs/Data Structures
Defined functions: `foo`, `bar`. Key file-scope objects or value carriers: `d`, `l1`.

## Control Flow
Inline assembly is used either as the thing being tested or as a size/alignment anchor that forces exact backend decisions. Control is split across a small helper set: `foo`, `bar`.

## Dependencies
Harness dependencies: the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression.

## Test/Build Signals
Option surface: `dg-options "-mabi=32 -mhard-float -mips1 -EB"`. Post-build checks: positive assembler regexes.
