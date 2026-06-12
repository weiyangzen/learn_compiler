# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-19.c

## Purpose
Verifies result typing when `_BitInt` values interact with complex integers whose rank matches the host `int` and `long long` widths minus one bit.

## Important APIs/Data Structures
Function `foo(_Complex int ci, _Complex long long cl)` builds `_BitInt` values `bi` and `bl`, then uses `_Generic` and `static_assert` to confirm that arithmetic keeps the complex type.

## Control Flow
Single function with compile-time assertions only.

## Dependencies
Requires `-std=gnu23` and `_BitInt` support.

## Integration Points
Exercises the usual arithmetic conversions between `_BitInt` and `_Complex` integer types in GNU mode.

## Risks
Complex arithmetic often uses separate typing paths from scalar arithmetic, so `_BitInt` integration bugs can show up here even if plain arithmetic is correct.

## Test/Build Signals
Compile-only signal. The assertions must pass with no unsupported-operation diagnostics.
