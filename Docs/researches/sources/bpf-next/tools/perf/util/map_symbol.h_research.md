# Research: sources/bpf-next/tools/perf/util/map_symbol.h

Source group: `group-004556-6008f527a1d8`
Grouped report: `Docs/researches/groups/group-004556-6008f527a1d8_research.md`

## `sources/bpf-next/tools/perf/util/map_symbol.h`
- Purpose: declarations for symbolized address tuples.
- Important symbols:
  - `struct map_symbol { thread, map, sym }`
  - `struct addr_map_symbol { map_symbol + addr/al_addr/al_level/phys_addr/data_page_size }`
- Dependencies: only forward declarations plus `u64`.
- Integration role: common transport type for resolved sample IPs, memory addresses, branches, and unwind output.
- Risks: ownership is non-obvious without the `.c` helpers; users must know when references are borrowed vs retained.
- Study notes: `addr` is the original sampled address; `al_addr` is the translated address used for lookup.
