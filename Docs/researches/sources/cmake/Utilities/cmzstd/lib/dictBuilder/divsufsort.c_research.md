# Research: sources/cmake/Utilities/cmzstd/lib/dictBuilder/divsufsort.c

## Purpose
`divsufsort.c` vendors the `libdivsufsort-lite` suffix-array and Burrows-Wheeler transform implementation used by zstd's legacy dictionary trainer. Its role in this subset is to sort all suffixes of the concatenated training corpus efficiently enough for pattern discovery in `zdict.c`.

## Important APIs/data structures
- Exported entry points:
  - `divsufsort(const unsigned char *T, int *SA, int n, int openMP)`
  - `divbwt(const unsigned char *T, unsigned char *U, int *A, int n, unsigned char *num_indexes, int *indexes, int openMP)`
- Core internal stages called by the exports:
  - `sort_typeBstar()`: classifies suffixes, populates buckets, and sorts type B* substrings.
  - `sssort()`: substring sorting routine for type B* groups.
  - `trsort()`: tandem-repeat/introspective sorting pass used to finish B* ordering.
  - `construct_SA()`: builds the full suffix array from bucketed and sorted partial state.
  - `construct_BWT()` / `construct_BWT_indexes()`: build BWT output and optional secondary indexes.
- Supporting machinery includes bucket macros (`BUCKET_A`, `BUCKET_B`, `BUCKET_BSTAR`), several explicit stacks for iterative recursion elimination, and many inline comparison / partition helpers.

## Control flow
`divsufsort()` validates inputs, allocates bucket arrays, calls `sort_typeBstar()` to classify and sort the special B* suffixes, then calls `construct_SA()` to induce the full suffix array. `sort_typeBstar()` performs the heaviest algorithmic work: it counts character pairs into buckets, identifies B* suffix positions, sorts those substrings with `sssort()` (optionally guarded by OpenMP critical sections), computes inverse ranks, and finalizes ordering with `trsort()`.

`divbwt()` follows a parallel structure but ends in `construct_BWT()` or `construct_BWT_indexes()` instead of `construct_SA()`. That path reuses the same B* sorting stage and then derives the transform plus the primary index from the induced suffix order.

The rest of the file is dominated by low-level sorting primitives: insertion sort for small groups, block-based merges, pivot selection, partitioning, tandem-repeat sort stacks, and induced-sorting loops that avoid recursion through manual stack frames.

## Dependencies
- Standard C headers for assertions, allocation, and diagnostics.
- `divsufsort.h` for public prototypes and the `openMP` control parameter.
- Optional compiler-specific behavior:
  - Clang and MSVC warning suppression.
  - OpenMP-sensitive sections inside `sort_typeBstar()` when compiled with such support.

## Integration points
- `zdict.c` calls `divsufsort()` inside `ZDICT_trainBuffer_legacy()` to obtain a suffix array over the full training buffer before scanning for profitable repeated substrings.
- The file is otherwise self-contained; no zstd internals are referenced directly here.
- Although `divbwt()` is not used in the visible subset, it provides a reusable transform entry point for other build configurations that include this vendor code.

## Risks
- This is a dense, performance-tuned suffix sorter with extensive pointer/index arithmetic and custom stack management; regression risk is high if modified casually.
- Input length and suffix-array storage are `int`-based, so callers must respect the algorithm's addressable-size limits.
- Optional OpenMP paths introduce synchronization subtleties around parallel substring sorting.
- The code intentionally suppresses some compiler warnings about narrowing and constant conditions, which can hide portability issues if surrounding assumptions change.

## Test/build signals
- Successful compilation depends on compiler compatibility with aggressive inline-heavy C and the warning suppressions at the top of the file.
- The exported APIs return `0`, primary index, or negative error codes (`-1`, `-2`), so tests should assert exact return conventions rather than zstd-style `size_t` errors.
- The presence of `openMP` plumbing is a strong signal that build/test matrices should include both OpenMP-enabled and disabled builds for the legacy trainer path.
