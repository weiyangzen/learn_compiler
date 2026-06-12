# Research: sources/gcc/gcc/testsuite/gcc.dg/volatile-bitfields-1.c

## Purpose
This runtime test validates strict handling of volatile bitfields packed into one `unsigned short`. It ensures reads of adjacent 8-bit volatile fields produce the initialized values.

## Important APIs/data structures
- `BitStruct` contains `volatile unsigned short a:8, b:8;`.
- Global `bits = {1, 2}` supplies the test data.
- `check(int i, int j)` verifies the two observed values and aborts on mismatch.

## Control flow
- `main()` calls `check(bits.a, bits.b)`.
- `check()` prints `"FAIL"` and aborts if the observed values are not `1` and `2`.

## Dependencies
- `-fstrict-volatile-bitfields` is essential to the test intent.
- Uses `puts` and `abort`.

## Integration points
- Protects volatile access semantics in the presence of packed bitfields and target load/store decisions.

## Risks
- It validates only read behavior, not writeback or partial update semantics.
- The packed layout assumption is tied to the declared base type and field widths.

## Test/build signals
- `dg-options "-fstrict-volatile-bitfields"`.
- `dg-do run`.
- Runtime pass if both bitfield reads yield the initialized values.
