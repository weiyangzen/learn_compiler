# Research: sources/binutils-gdb/gprofng/src/HeapData.h

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/HeapData.h`
- Purpose: `Histable` subtype for heap-callstack aggregation.
- Important symbols: total-name/id constants, byte bucket constants, getters for alloc/leak totals and per-bucket distributions, peak-memory tracking vectors.
- Key API: `addAllocEvent`, `addLeakEvent`, `setPeakMemUsage`, `setAllocStat`, `setLeakStat`, `get_addr()` returning `stackId`.
- Dependencies: `Histable`, `Vector`, `gp-time.h`, `data_pckts.h`.
- Integration role: heap analogue of `FileData`.
- Study notes: `histType` defaults to `HEAPCALLSTACK`; `id` and `stackId` are distinct and both are used by higher-level code.
