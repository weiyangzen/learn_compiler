# Research: sources/gcc/libgcc/libgcov-merge.c

## Purpose
Defines the counter-merge routines used when new execution data is combined with an existing `.gcda` file or when gcov-tool merges profiles offline.

## Important APIs/data structures
- Merge functions: `__gcov_merge_add`, `__gcov_merge_ior`, `__gcov_merge_time_profile`, `__gcov_merge_topn`.
- Helper readers from `libgcov.h`: `gcov_get_counter`, `gcov_get_counter_target`, `gcov_get_counter_ignore_scaling`, `gcov_topn_add_value`.

## Control flow
Each merge function iterates through a counter array and consumes matching values from the gcda input stream. Add mode sums counts. IOR mode ORs target-address-style counters. Time-profile mode keeps the smallest positive timestamp-like value. Top-N mode interprets counters in grouped memory layout, reads an on-disk list of `(value,count)` tuples, merges them into the in-memory linked-list representation, and negates totals when values were dropped for bounded tracking.

## Dependencies
- `libgcov.h`.
- libc is optional; dummy no-op versions are emitted under `inhibit_libc`.

## Integration points
- Referenced from `struct gcov_info.merge[]`.
- Invoked by `libgcov-driver.c` while merging existing gcda data.
- Reused by `libgcov-util.c` for offline weighted profile manipulation.

## Risks
- Top-N merging has the most complexity and mixes counter scaling, linked-list state, and truncation semantics.
- Incorrect selection between normal counters and target-address counters would corrupt data interpretation.

## Test/build signals
- Build signal is correct symbol selection through `L_gcov_merge_*` macros.
- Runtime signal is stable accumulation semantics across repeated executions and weighted offline merges.
