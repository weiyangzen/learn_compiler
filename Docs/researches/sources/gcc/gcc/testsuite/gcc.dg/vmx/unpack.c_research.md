# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/unpack.c

## Purpose
This runtime test validates high-half and low-half unpack operations for signed chars, boolean chars, pixels, signed shorts, and boolean shorts.

## Important APIs/data structures
- Builtins under test are `vec_unpackh` and `vec_unpackl`.
- Inputs include `vector signed char`, `vector bool char`, `vector pixel`, `vector signed short`, and `vector bool short`.
- Outputs cover widened `vector signed short`, `vector bool short`, `vector unsigned int`, `vector signed int`, and `vector bool int`.
- Expected vectors are hand-written to reflect sign extension, boolean widening, and pixel field expansion.

## Control flow
- `test()` initializes inputs, outputs, and expected results.
- It computes both high and low unpack forms for each source family.
- It checks each result with `vec_all_eq`.

## Dependencies
- Uses VMX unpack builtins plus `harness.h`.
- `-Wno-shift-overflow` is added because some expected-value constructions use large constant shifts.

## Integration points
- Covers widening conversions that sit at the boundary between arithmetic semantics and byte-lane layout.
- Pixel unpack checks are especially valuable because they encode packed subfields into wider integer lanes.

## Risks
- Expected constants embed layout assumptions that are easy to misread during maintenance.
- Only a small set of source patterns is covered.

## Test/build signals
- `dg-additional-options "-Wno-shift-overflow"`.
- Runtime equality checks for all high/low unpack results.
