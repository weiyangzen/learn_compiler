# Research: sources/gcc/libbacktrace/sort.c

## Purpose
Supplies an in-tree quicksort that avoids heap allocation, preserving signal-safety and predictable behavior inside libbacktrace internals.

## Important APIs and Data Structures
- `backtrace_qsort` is the exported generic sorter.
- `swap` performs byte-wise element exchange for arbitrary record sizes.
- The function accepts a standard comparator callback and raw memory buffer.

## Control Flow
The algorithm swaps the middle element to the front as a pivot, partitions in place, then recurses only on the smaller partition while tail-recursing iteratively on the larger one. That structure caps stack depth at `O(log n)` for the intended near-sorted debug and symbol tables.

## Dependencies
Uses only basic C headers plus libbacktrace declarations from `internal.h`. It is intentionally independent of libc `qsort`.

## Integration Points
COFF and XCOFF symbol-table builders in this file set call `backtrace_qsort` to prepare address-ordered lookup arrays. Fileline and include-range tables also rely on this helper.

## Risks
Comparator misuse or unstable assumptions about nearly sorted inputs can still produce poor partitioning. Because swap is byte-wise, very large element sizes increase CPU cost compared with type-aware sorting.

## Test/Build Signals
`stest.c` is the direct regression test for this implementation. The absence of allocation during sort is a build-time design signal rather than something checked dynamically here.
