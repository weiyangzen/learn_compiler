# Research: sources/cmake/Utilities/cmzstd/lib/dictBuilder/divsufsort.h

## Purpose
`divsufsort.h` is the public header for the vendored `libdivsufsort-lite` component. It declares the suffix-array and Burrows-Wheeler transform entry points consumed by the legacy dictionary builder.

## Important APIs/data structures
- `int divsufsort(const unsigned char *T, int *SA, int n, int openMP);`
  - Builds the suffix array `SA` for input string `T[0..n-1]`.
- `int divbwt(const unsigned char *T, unsigned char *U, int *A, int n, unsigned char *num_indexes, int *indexes, int openMP);`
  - Builds the Burrows-Wheeler transform, optionally using caller-provided temp storage and optional secondary indexes.
- No structs are declared; the interface is intentionally minimal and buffer-oriented.

## Control flow
The header itself has no logic, but it defines the contract that callers follow. A caller allocates the required arrays, passes the input length as `int`, and optionally enables OpenMP acceleration. `divsufsort.c` then performs the sorting/transform work and returns either success or a small negative error code.

## Dependencies
- None beyond standard C types already expressible in the prototypes.
- The include guard `_DIVSUFSORT_H` protects multiple inclusion.

## Integration points
- `zdict.c` uses `divsufsort()` in `ZDICT_trainBuffer_legacy()` to build the suffix array backing the legacy pattern-mining algorithm.
- The `openMP` flag in the prototype exposes an integration seam for callers that want deterministic single-thread behavior versus potentially parallel sorting.

## Risks
- The API relies on `int` lengths and indexes, which constrains maximum input size and must match the implementation's assumptions.
- The header documents that some pointers may alias (`U` can be `T`, `A` can be `NULL`), so misuse by callers can lead to hard-to-debug memory corruption if the contract is violated.
- Because it is a vendored third-party API, local modifications can make future updates or diff-based audits harder.

## Test/build signals
- Build success here is mostly about consistent prototype matching between callers and `divsufsort.c`.
- The comments define the expected error conventions (`0`, primary index, `-1`, `-2`), giving tests a clear observable contract.
- Since the header surfaces the OpenMP toggle, integration tests can validate both `openMP=0` and enabled paths without changing the implementation.
