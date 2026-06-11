# Research: sources/bpf-next/tools/perf/util/mem-info.c

Source group: `group-004556-6008f527a1d8`
Grouped report: `Docs/researches/groups/group-004556-6008f527a1d8_research.md`

## `sources/bpf-next/tools/perf/util/mem-info.c`
- Purpose: reference-counted lifecycle management for `struct mem_info`.
- Important symbols:
  - `mem_info__new()`, `mem_info__get()`, `mem_info__put()`, `mem_info__clone()`.
  - `mem_info__put()` frees embedded `addr_map_symbol` references before releasing the container.
- Dependencies: `map_symbol` copy/exit helpers and rc-check/refcount primitives.
- Integration role: memory samples keep both instruction and data address resolutions plus `perf_mem_data_src`; this file owns that bundle.
- Risks: clone is shallow for symbol pointers but safe for map/thread references; correctness relies on DSO/map lifetime.
- Study notes: very small file; the main thing to remember is that both embedded address tuples are ownership-bearing.
