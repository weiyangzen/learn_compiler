# Research: sources/bpf-next/tools/perf/util/map_symbol.c

Source group: `group-004556-6008f527a1d8`
Grouped report: `Docs/researches/groups/group-004556-6008f527a1d8_research.md`

## `sources/bpf-next/tools/perf/util/map_symbol.c`
- Purpose: small ownership helpers for `(thread,map,symbol)` tuples and address-augmented variants.
- Important symbols:
  - `map_symbol__exit()` / `addr_map_symbol__exit()` release held `thread` and `map` references.
  - `map_symbol__copy()` / `addr_map_symbol__copy()` duplicate the retained references and value fields.
- Dependencies: `thread__get/zput`, `map__get/zput`.
- Integration role: these helpers are used throughout callchain, mem-info, and stitching code to avoid leaking map/thread references.
- Risks: `sym` is copied shallowly; lifetime is assumed to be governed by the owning DSO/map, not by `map_symbol`.
- Study notes: this file is simple but important because many higher-level structs embed `map_symbol` by value.
