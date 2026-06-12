# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-102.c

## Purpose
Regression test for left-shifting a large `_BitInt` bit-field that follows a 31-bit unnamed padding field.

## Important APIs/Data Structures
`struct S` contains `int : 31;` followed by `_BitInt(129)` or `_BitInt(63)` field `b`. `foo(int a)` performs `s.b <<= a;`.

## Control Flow
Single compound assignment in one function.

## Dependencies
Requires `-std=c23 -O2` and a `bitint` target.

## Integration Points
Exercises extraction, shift, masking, and reinsertion of a wide bit-field with unusual placement caused by the leading anonymous field.

## Risks
Bitfield-position bugs often depend on exact offsets and widths. This one targets a non-byte-aligned layout that can break combine or store-merging logic.

## Test/Build Signals
Compile-only signal.
