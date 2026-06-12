# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/bfxil_1.c

## Purpose
This runtime-plus-codegen regression checks that assigning one bitfield subfield into another is recognized as a `bfxil` opportunity on AArch64. The two variants differ only in endianness and the bit offset that should be selected.

## Important APIs/Data Structures
The main data structure is the `bitfield` struct whose layout creates the extract/insert pattern. The helper `bfxil` updates one named bitfield and returns the struct, while `main` validates the semantic result with `abort`. Locally visible functions: `bfxil`; `main`.

## Control Flow
`main` seeds a static `bitfield`, calls `bfxil`, and checks that the destination subfield equals the source subfield. In parallel, `dg-final` scans the saved assembly for one `bfxil` instruction with the endian-specific bit offset encoded in the source comments.

## Dependencies
Dependencies are the effective-target endianness gate, `-O2 --save-temps -fno-inline`, and the AArch64 bitfield combine logic. DejaGnu target filters make the test architecture-sensitive.

## Integration Points
It integrates with structure-layout knowledge, bitfield lowering, and the target combine that prefers `bfxil` over a longer extract/insert sequence.

## Risks
Bitfield ABI or layout changes directly affect the expected shift amount, so the scan is tightly coupled to structure packing semantics.

## Test/Build Signals
Execution mode: `/* { dg-do run { target aarch64*-*-* } } */`. Target/options gates: `/* { dg-options "-O2 --save-temps -fno-inline" } */`; `/* { dg-require-effective-target aarch64_little_endian } */`. Assembler/dump checks: `/* { dg-final { scan-assembler "bfxil\tx\[0-9\]+, x\[0-9\]+, 16, 8" } } */`.
