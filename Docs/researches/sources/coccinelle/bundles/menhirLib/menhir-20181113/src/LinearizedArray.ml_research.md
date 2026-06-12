# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/LinearizedArray.ml

## Purpose
Stores an array-of-arrays as one flat data array plus an entry-offset array.

## Important APIs/data structures
`'a t` is a pair `(data, entry)`. Public operations are `make`, `read`, `write`, `length`, `row_length`, `read_row`, and generic accessor variants `row_length_via`, `read_via`, and `read_row_via`.

## Control flow
`make` computes prefix offsets in `entry`, then fills the flat `data` array by scanning rows left to right. Read/write operations compute `entry.(i) + j` after bounds assertions. Row-reading helpers reconstruct list views over stored slices.

## Dependencies
Uses standard arrays and lists only.

## Integration points
`InspectionTableInterpreter.ml` uses the generic `read_row_via` helper with `PackedIntArray.get` to decode packed linearized parser tables without first unpacking them into native arrays.

## Risks
`length` returns `Array.length entry`, which is actually `row_count + 1`, mirroring the internal representation rather than user intuition. Callers must understand that convention. Recursive row reconstruction may allocate heavily for large rows.

## Test/build signals
The main signal is correct decoding of packed table data in inspection mode. Any offset bug would surface quickly in item or RHS decoding.
