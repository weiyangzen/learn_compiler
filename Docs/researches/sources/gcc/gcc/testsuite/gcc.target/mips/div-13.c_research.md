# Research: sources/gcc/gcc/testsuite/gcc.target/mips/div-13.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, exercising a small, purpose-built code shape centered on `f1`.

## Important APIs/Data Structures
Type aliases/data wrappers: `int32_t`, `uint32_t`, `int64_t`, `uint64_t`. Defined functions: `f1`, `f2`, `f3`, `f4`. Key file-scope objects or value carriers: `int32_t`, `uint32_t`, `int64_t`, `uint64_t`.

## Control Flow
Control is split across a small helper set: `f1`, `f2`, `f3`, `f4`.

## Dependencies
Harness dependencies: the exact `dg-options` backend configuration, assembler-output scanning.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The ultimate integration point is DejaGnu post-processing of emitted assembler or dumps.

## Risks
Assembler regexes are brittle: mnemonic aliases, harmless scheduling changes, or formatting differences can fail the test without a semantic regression.

## Test/Build Signals
Option surface: `dg-options "(-mips16) -mgp64"`. Post-build checks: assembler count regexes, positive assembler regexes.
