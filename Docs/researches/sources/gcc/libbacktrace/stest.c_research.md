# Research: sources/gcc/libbacktrace/stest.c

## Purpose
Acts as the dedicated regression test for libbacktrace's custom `backtrace_qsort` implementation.

## Important APIs and Data Structures
- `struct test` stores one input/output sorting case.
- `compare` is the integer comparator passed into `backtrace_qsort`.
- `main` iterates over the static test matrix and reports mismatches.

## Control Flow
The program copies each test input into a working array, sorts it with `backtrace_qsort`, and compares the result against the expected output. On mismatch it prints the produced ordering and increments a failure counter before exiting nonzero.

## Dependencies
Depends on libc memory utilities and the `backtrace_qsort` declaration from `internal.h`.

## Integration Points
This is the direct validation layer for `sort.c`, which is itself consumed by symbol and line-table builders across libbacktrace.

## Risks
Coverage is intentionally small and integer-specific, so it checks algorithmic behavior more than generic ABI corner cases such as large record sizes or unusual comparators.

## Test/Build Signals
Produces a plain process exit status rather than per-case PASS output. A clean run signals that the non-allocating quicksort preserves expected order across sorted, reverse-sorted, mixed, and duplicate-heavy inputs.
