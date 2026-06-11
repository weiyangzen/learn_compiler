# Research: sources/bpf-next/tools/perf/util/mem-info.h

Source group: `group-004556-6008f527a1d8`
Grouped report: `Docs/researches/groups/group-004556-6008f527a1d8_research.md`

## `sources/bpf-next/tools/perf/util/mem-info.h`
- Purpose: public definition of refcounted `struct mem_info`.
- Important symbols/config:
  - `DECLARE_RC_STRUCT(mem_info)` fields: `iaddr`, `daddr`, `data_src`, `refcnt`.
  - Inline accessors for the two address tuples and the `data_src`.
- Dependencies: Linux perf-event header for `union perf_mem_data_src`, `map_symbol.h`, rc-check.
- Integration role: passed around anywhere a sample’s instruction/data-memory relationship must be preserved.
- Risks: as with other rc structs, consumers must pair `get/put`.
- Study notes: `iaddr` is instruction-side context, `daddr` is data-side context.
