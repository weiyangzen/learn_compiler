# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/PackedIntArray.ml

## Purpose
Stores immutable integer arrays compactly in strings by choosing a bit width and packing values densely.

## Important APIs/data structures
`type t = int * string` pairs bit width `k` with packed bytes. Key functions are `magnitude`, `pack`, `get1`, `get`, and `unflatten1`.

## Control flow
`pack` scans the source array for the maximum required magnitude, rounded to a power-of-two bit width dividing the machine word. It then chooses one of two encodings: multiple entries per byte for `k <= 8`, or multiple bytes per entry for larger widths. `get` decodes by specialized cases for widths 1, 2, 4, 8, 16, and 32. `unflatten1` treats a packed bit-vector as a flattened 2D bitmap.

## Dependencies
Uses `Stdcompat`, `Bytes`, `String`, and `Sys.word_size`.

## Integration points
This module underpins compact parser tables in `InspectionTableFormat`, `InspectionTableInterpreter`, and any code that wants compressed integer matrices such as nullable/FIRST sets.

## Risks
Negative numbers force full-word storage, so compression degrades sharply. The decoder only supports up to 32-bit element widths even on 64-bit systems, and the code assumes indices are in bounds. Packed representation is immutable and optimized for generated tables, not arbitrary mutation.

## Test/build signals
Correct table decoding in inspection mode is the main external signal. Encoding/decoding mismatches would break symbol and item interpretation quickly.
