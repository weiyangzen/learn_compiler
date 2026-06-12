# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-42.c

## Purpose
- Exercises `_BitInt` bit-fields inside structs, including arithmetic, multiplication, comparisons, shifts, and field preservation.
- Covers 156-bit, 495-bit, and one focused 575-bit bit-field access case.

## Important APIs/Data Structures
- `struct S156`, `struct T156`
- `struct S495`, `struct T495`
- `struct T575`
- `test156`, `test495`, `test575`

## Control Flow
- `test156` and `test495` update selected bit-fields in an output array and return one additional sum.
- `main` initializes arrays of structs, presets untouched fields to sentinel values, calls the helpers on two subranges, and checks both changed and unchanged fields.
- `test575` returns `q->b + x` from a signed 382-bit field stored inside a 575-bit carrier.

## Dependencies
- Width guards at 156, 495, and 575 bits.
- `noipa`

## Integration Points
- Runtime coverage for front-end layout and backend access of `_BitInt` bit-fields, not just plain scalars.
- Particularly useful for packed-field extraction and insertion code paths.

## Risks
- Bit-field reads and writes can mis-handle sign extension or mask width.
- Updating one field must not corrupt adjacent fields in the same storage unit.
- Large left shifts of bit-field values can expose truncation bugs after extraction.

## Test/Build Signals
- `dg-do run` with `target bitint`.
- Uses `-std=c23 -pedantic-errors`.
- Expensive optimization and LTO skips are present.
