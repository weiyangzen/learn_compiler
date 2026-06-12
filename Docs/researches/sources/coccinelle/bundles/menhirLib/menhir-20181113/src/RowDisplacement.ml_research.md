# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/RowDisplacement.ml

## Purpose
Compresses sparse two-dimensional tables using row displacement, a classic parser-table optimization.

## Important APIs/data structures
`'a table` is `(displacement : int array, data : 'a array)`. Sparse rows are represented internally as `(column_index * value) list`. Public operations are `compress`, `get`, and `getget`, with `encode`/`decode` handling signed displacements using the low bit.

## Control flow
`compress` first converts each row into a sparse representation and ranks rows by decreasing number of significant entries. It then incrementally fits each row into a shared `InfiniteArray` by searching for the leftmost compatible displacement, writes significant cells only, and records the encoded displacement. `get` decodes the row offset and indexes into the shared data array.

## Dependencies
Depends directly on `InfiniteArray` and standard arrays/lists.

## Integration points
This is a storage optimization layer suitable for parser tables that have many insignificant cells. It pairs well with `PackedIntArray` because encoded displacements are kept nonnegative.

## Risks
`get` is only valid for significant entries from the original table; reading an insignificant cell can assert-fail or return unrelated data. Compression quality depends on the row-sorting heuristic and caller-supplied insignificance predicate.

## Test/build signals
There are no local tests. Validation typically comes from checking that significant entries round-trip through `compress` and `get`, and from downstream table consumers behaving correctly.
