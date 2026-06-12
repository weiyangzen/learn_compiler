# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-101.c

## Purpose
Checks compound XOR assignment on a full-width `_BitInt` bit-field stored inside a struct.

## Important APIs/Data Structures
Width macro `N` selects 129 or 63 bits, `struct S { _BitInt(N) b : N; } s;`, and `foo` performs `s.b ^= 42;`.

## Control Flow
Single statement in `foo`, no runtime path.

## Dependencies
Requires `_BitInt` support and `-std=c23`.

## Integration Points
Exercises read-modify-write handling for bit-fields whose width equals the underlying `_BitInt` mode width.

## Risks
Full-width bit-fields are easy to mishandle because there is little or no spare storage width. This catches incorrect masking or extraction logic.

## Test/Build Signals
Compile-only signal; successful lowering is the key result.
