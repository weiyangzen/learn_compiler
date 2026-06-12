# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-17.c

## Purpose
Explores `_BitInt` in struct layout and bit-field semantics, including zero-width fields, promoted expression types, and ABI-sensitive size/alignment expectations on LP64 x86-64.

## Important APIs/Data Structures
Defines structs `S1` through `S6`, several `_BitInt` bit-fields, and `static_assert` checks using `_Generic` to verify expression result types. On LP64 x86-64, the file also asserts exact `sizeof` and `alignof` values.

## Control Flow
The file is compile-time only. After defining the structs, it uses `_Generic`-based assertions and then, on one target family, ABI assertions for layout.

## Dependencies
Requires `-O2 -std=c23 -pedantic-errors`; some checks are gated by `__BITINT_MAXWIDTH__` and `defined(__x86_64__) && __LP64__`.

## Integration Points
Touches parser support for `_BitInt` bit-fields, layout rules for zero-width fields, integer promotions for bit-field expressions, and backend ABI decisions.

## Risks
ABI-sensitive expectations make this a strong guard against layout regressions. A failure can indicate either semantic typing problems or target-specific packing/alignment drift.

## Test/Build Signals
Compile-only signal through `static_assert`. On LP64 x86-64, exact size and alignment are part of the contract.
