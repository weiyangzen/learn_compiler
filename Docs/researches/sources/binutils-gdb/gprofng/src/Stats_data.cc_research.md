# Research: sources/binutils-gdb/gprofng/src/Stats_data.cc

Source group: `group-000472-8c8043b32979`
Grouped report: `Docs/researches/groups/group-000472-8c8043b32979_research.md`

## `sources/binutils-gdb/gprofng/src/Stats_data.cc`
- Purpose: computes a compact statistics view over packet/sample data, currently aggregating `PrUsage` counters such as faults, swaps, blocks, messages, context switches, system calls, and I/O characters.
- Important symbols/config: `Stats_data::compute_data()` sums `PrUsage` fields across a `DataView`; `create_stats_item()` builds `Stats_item` entries tagged as `VT_LLONG`; `sum()` merges another `Stats_data` by position.
- Dependencies/integration: depends on `DataView`, `Sample`, `PrUsage`, `Table.h`, `Exp_Layout` types, and localization macros for user-visible labels; acts as a presentation-oriented aggregation layer above packet storage.
- Risks/study notes: `fetchPrUsage()` allocates `new PrUsage` when a sample lacks usage and the caller never frees it, so missing data leaks; `sum()` assumes identical item count/order across datasets; labels are shared pointers, not duplicated.
