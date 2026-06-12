# Research: sources/gcc/gcc/mem-stats-traits.h

## Purpose
Defines the classification enum and display-name table used by GCC's memory-statistics tracking infrastructure.

## Important APIs/data structures
- `enum mem_alloc_origin` with categories such as `HASH_TABLE_ORIGIN`, `VEC_ORIGIN`, `GGC_ORIGIN`, and `ALLOC_POOL_ORIGIN`.
- `mem_alloc_origin_names[]`: parallel string table used for human-readable reporting.

## Control flow
- No runtime control flow beyond static table lookup by consumers.

## Dependencies
- Standalone header guarded by `GCC_MEM_STATS_TRAITS_H`.
- Consumed by `mem-stats.h` for display and grouping.

## Integration points
- The enum values are the category keys that higher-level memory accounting code aggregates and dumps.

## Risks
- The enum and name table must remain in lockstep.
- Adding a new origin without updating consumers or the display array would misreport statistics.

## Test/build signals
- Build signal is simple compilation and correct inclusion from `mem-stats.h`.
- Runtime signal is readable, correctly grouped memory-usage dumps.
