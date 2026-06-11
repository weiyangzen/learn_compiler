# Research: sources/bpf-next/tools/perf/util/mem-events.h

Source group: `group-004556-6008f527a1d8`
Grouped report: `Docs/researches/groups/group-004556-6008f527a1d8_research.md`

## `sources/bpf-next/tools/perf/util/mem-events.h`
- Purpose: declarations for memory-event descriptors, record flags, formatting helpers, C2C stats, and memory-stat bucketing enums.
- Important symbols/config:
  - `struct perf_mem_event`
  - `PERF_MEM_EVENTS__*` indices
  - `struct c2c_stats`
  - `enum mem_stat_type` and the related per-dimension bucket enums
- Dependencies: perf PMU/event/mem-info types via forward declarations.
- Integration role: shared contract for perf mem recording and reporting components.
- Risks: globally exposed mutable arrays (`perf_mem_events`, `perf_mem_record`) make shared state visible across the subsystem.
- Study notes: use the enums here to interpret the switch tables in `mem-events.c`.
