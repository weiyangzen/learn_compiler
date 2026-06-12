# Research: sources/gcc/gcc/testsuite/gcc.target/xstormy16/sfr/27_if0_sfrw_bitfield_f.c

## Purpose
This xstormy16 SFR regression checks a word-sized memory-mapped register access at bit 15. The C code is intentionally tiny so the backend either branches when the tested bit is clear with the specialized SFR instruction sequence or exposes a code-generation regression.

## Important APIs/Data Structures
A local `BitField` layout models the register one bit at a time, so field order itself is part of the test contract. `Do` contains the operation under test, while `main` seeds the emulated SFR contents and checks the result. The source uses literal masks/initializers such as 0x7f14, 0x7f10, 0x1234, 0xedcb to make the expected bit state explicit.

## Control Flow
`main` writes known values through the SFR pointers, calls `Do`, and interprets the first character of the returned status string as pass/fail. `Do` performs one or two nested bit tests so the compiler has to preserve branch polarity and SFR addressing.

## Dependencies
The file depends on xstormy16-specific DejaGNU options, notably `/* { dg-options { -nostartfiles below100.o -Tbelow100.ld -O2 } } */` when present, plus the low-address startup objects `below100.o` and `below100.ld`. It also depends on volatile semantics so the compiler cannot fold the memory-mapped accesses away.

## Integration Points
The test integrates with the xstormy16 backend instruction selector, especially the paths that recognize SFR bit branches and `set1`/`clr1` operations. The explicit register addresses keep the access in the special-function-register range that those combines expect.

## Risks
The test is sensitive to bitfield layout rules, exact SFR address ranges, and backend peepholes that may legally change instruction spelling. If the linker script, target headers, or volatile lowering change, the scan can fail even when functional behavior still looks similar.

## Test/Build Signals
Primary signals are the final directives /* { dg-final { scan-assembler "mov.b r., *32533" } } */. A `main` function provides a concrete functional check in addition to the assembler scan.
