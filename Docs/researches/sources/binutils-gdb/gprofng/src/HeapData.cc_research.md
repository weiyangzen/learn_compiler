# Research: sources/binutils-gdb/gprofng/src/HeapData.cc

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/HeapData.cc`
- Purpose: implementation of heap aggregation record.
- Important behavior:
  - `init()` zeroes counts/bytes, resets peak metadata, and initializes allocation/leak size-bucket stats with smallest set to `_10TB`.
  - copy constructor duplicates cumulative counters plus peak stack/timestamp vectors.
  - `setPeakMemUsage()` records all stack ids/timestamps tied for maximum observed heap size.
  - `setAllocStat()` / `setLeakStat()` bucket sizes into fixed ranges from bytes to terabytes.
- Dependencies: `util` allocation helpers, constants from `HeapData.h`.
- Integration role: payload object produced by `HeapActivity` and consumed by `Hist_data`.
- Risks: raw duplication of vectors is manual; bucket thresholds are inclusive upper bounds, so classification policy is embedded here.
