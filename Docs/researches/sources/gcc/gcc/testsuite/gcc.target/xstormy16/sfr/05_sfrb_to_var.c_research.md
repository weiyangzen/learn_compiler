# Research: sources/gcc/gcc/testsuite/gcc.target/xstormy16/sfr/05_sfrb_to_var.c

## Purpose
- Checks a load from the special location back into ordinary dataflow against a fixed memory-mapped special-function register accessed through an absolute address.
- This specifically exercises xstormy16 handling of a byte access path.

## Important APIs/Data Structures
- The visible surface is a tiny Do helper plus main, with the test outcome encoded either as final memory contents or a small success/failure return path.
- The addressable object is exposed through macros such as SFR, SFRA, or SFRB, forcing the backend to honor absolute-address volatile accesses.
- The observable object is a byte quantity, so the emitted instruction width is part of the oracle.

## Control Flow
- main seeds the special location, calls Do, and returns zero only if the post-call memory image matches the expected transformed value.
- The interesting behavior is in code generation rather than host-side algorithmics; each file isolates one addressing mode or bit-manipulation case.

## Dependencies
- /* { dg-options { -nostartfiles below100.o -Tbelow100.ld -O2 } } */
- The file-local DejaGNU directives typically add -nostartfiles below100.o -Tbelow100.ld -O2, tying the test to the xstormy16 startup object and linker script.
- It depends on hardcoded addresses such as 0x7f14 and 0x7f10 plus volatile semantics to keep the memory access visible to the optimizer.

## Integration Points
- This file is one member of a systematic xstormy16 regression matrix; neighboring files vary width, bit index, storage class, and bitfield-vs-raw access while keeping the overall pattern fixed.
- The main integration point is the GCC testsuite assembler scan, which treats a specific mnemonic or address form as the regression oracle.

## Risks
- Each case is intentionally narrow, so correctness relies on the whole matrix rather than any single file covering all low-memory operations.
- The test is brittle with respect to exact assembler spelling and immediate/address formatting in the generated output.

## Test/Build Signals
- /* { dg-options { -nostartfiles below100.o -Tbelow100.ld -O2 } } */
- /* { dg-final { scan-assembler "mov.b r., *32532" } } */
- Local assembler expectation(s): `mov.b r., *32532`.
