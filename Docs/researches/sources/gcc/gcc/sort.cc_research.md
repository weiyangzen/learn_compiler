# Research: sources/gcc/gcc/sort.cc

## Purpose
Implements GCC’s deterministic replacement for `qsort`/`qsort_r`, optimized for compiler workloads. It favors predictable behavior and small-element performance, using sorting networks for tiny arrays and merge sort for larger ones.

## Important APIs/Data Structures
- `sort_ctx` and `sort_r_ctx` carry comparator pointers, element size, element count, output buffer, and the cutoff for network sorting.
- `gcc_qsort`, `gcc_sort_r`, `gcc_stablesort`, and `gcc_stablesort_r` are the externally visible entry points.
- `cmp1`, `reorder23`, `reorder45`, `netsort`, and `mergesort` form the internal algorithm pipeline.
- Stability is encoded by passing a bitwise-negated `size`; stable mode lowers the sorting-network limit from 5 elements to 3.

## Control Flow
The public sort functions return immediately for `n < 2`, decode whether stable sorting is requested, allocate either a small stack scratch buffer or heap scratch storage, and then call `mergesort`. `mergesort` recursively sorts halves until `n <= nlim`, at which point `netsort` applies branch-light sorting networks for 2-5 elements. Merge steps compare the two sorted halves and copy elements into the output buffer with size-specialized fast paths for 8-byte and 4-byte elements. In checking builds, the result is validated against `qsort_chk`.

## Dependencies
Depends on `system.h` facilities such as `LIKELY`, `memcpy`, `memmove`, `xmalloc`, and GCC checking support. `sort_r_ctx` also relies on the `sort_r_cmp_fn` type supplied by included GCC headers.

## Integration Points
This file is a utility implementation used anywhere GCC wants a deterministic sort with `qsort`-compatible signatures. The stable wrappers simply route back through the same implementation using the encoded-size convention.

## Risks
The stable-sort marker is non-obvious and depends on callers never passing a naturally negative `ssize_t` interpretation for `size`. Comparator code may observe elements in temporary buffers, so callers must not rely on original storage addresses. The implementation optimizes for branch predictability rather than minimal comparisons, which is good for GCC’s typical cases but may be surprising to maintainers expecting textbook quicksort behavior.

## Test/Build Signals
There are no local selftests in this file. The primary build-time signal is the `CHECKING_P` validation path that re-runs `qsort_chk` to detect behavioral divergence from the expected order.
