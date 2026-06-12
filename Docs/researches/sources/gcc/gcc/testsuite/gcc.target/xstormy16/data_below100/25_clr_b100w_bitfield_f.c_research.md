# Research: sources/gcc/gcc/testsuite/gcc.target/xstormy16/data_below100/25_clr_b100w_bitfield_f.c

## Purpose
- Checks a bit-clear update against a __BELOW100__ symbol expected to live in low initialized data.
- This specifically exercises xstormy16 handling of a word bitfield-backed access path.

## Important APIs/Data Structures
- The visible surface is a tiny Do helper plus main, with the test outcome encoded either as final memory contents or a small success/failure return path.
- The addressable object is exposed as __BELOW100__ globals such as B100 and pointer aliases like p, forcing placement into the low-memory region.
- A local BitField struct maps C bitfield syntax onto the special address class, so field extraction and insertion become part of the backend check.

## Control Flow
- main seeds the special location, calls Do, and returns zero only if the post-call memory image matches the expected transformed value.
- The interesting behavior is in code generation rather than host-side algorithmics; each file isolates one addressing mode or bit-manipulation case.

## Dependencies
- /* { dg-options { -nostartfiles below100.o -Tbelow100.ld -O2 } } */
- The file-local DejaGNU directives typically add -nostartfiles below100.o -Tbelow100.ld -O2, tying the test to the xstormy16 startup object and linker script.
- It depends on the __BELOW100__ attribute and the linker script placing the symbol into the low-address region expected by the backend.

## Integration Points
- This file is one member of a systematic xstormy16 regression matrix; neighboring files vary width, bit index, storage class, and bitfield-vs-raw access while keeping the overall pattern fixed.
- The main integration point is the GCC testsuite assembler scan, which treats a specific mnemonic or address form as the regression oracle.

## Risks
- Each case is intentionally narrow, so correctness relies on the whole matrix rather than any single file covering all low-memory operations.
- The test is brittle with respect to exact assembler spelling and immediate/address formatting in the generated output.

## Test/Build Signals
- /* { dg-options { -nostartfiles below100.o -Tbelow100.ld -O2 } } */
- /* { dg-final { scan-assembler "clr1 B100\\+1,#7" } } */
- Local assembler expectation(s): `clr1 B100\\+1,#7`.
