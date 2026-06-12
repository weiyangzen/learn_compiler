# Research: sources/gcc/gcc/testsuite/gcc.target/xstormy16/sfr/17_if0_sfrw_bit_b.c

## Purpose
This xstormy16 SFR regression checks a word-sized memory-mapped register access at bit 11. The C code is intentionally tiny so the backend either branches when the tested bit is clear with the specialized SFR instruction sequence or exposes a code-generation regression.

## Important APIs/Data Structures
`SFRA`, `SFRB`, or `SFR` are volatile register macros backed by raw pointers to `0x7f14` and sometimes `0x7f10`. `Do` contains the operation under test, while `main` seeds the emulated SFR contents and checks the result. The source uses literal masks/initializers such as 0x7f14, 0x7f10, 0x0800, 0x1234 to make the expected bit state explicit.

## Control Flow
`main` writes known values through the SFR pointers, calls `Do`, and interprets the first character of the returned status string as pass/fail. `Do` performs one or two nested bit tests so the compiler has to preserve branch polarity and SFR addressing.

## Dependencies
The file depends on xstormy16-specific DejaGNU options, notably `/* { dg-options { -nostartfiles below100.o -Tbelow100.ld -O2 } } */` when present, plus the low-address startup objects `below100.o` and `below100.ld`. It also depends on volatile semantics so the compiler cannot fold the memory-mapped accesses away.

## Integration Points
The test integrates with the xstormy16 backend instruction selector, especially the paths that recognize SFR bit branches and `set1`/`clr1` operations. The explicit register addresses keep the access in the special-function-register range that those combines expect.

## Risks
The test is sensitive to bitfield layout rules, exact SFR address ranges, and backend peepholes that may legally change instruction spelling. If the linker script, target headers, or volatile lowering change, the scan can fail even when functional behavior still looks similar.

## Test/Build Signals
Primary signals are the final directives /* { dg-final { scan-assembler "mov.w r.,32532" } } */. A `main` function provides a concrete functional check in addition to the assembler scan.
