# Research: sources/bpf-next/tools/perf/scripts/python/mem-phys-addr.py

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/scripts/python/mem-phys-addr.py`
- Purpose: classifies `phys_addr` samples against `/proc/iomem` ranges and prints per-memory-type counts/percentages at trace end.
- Important symbols/config: immutable `IomemEntry`, `iomem` indexed by indentation level, `children` parent/child map, `load_mem_type_cnt` counter, and `event_name` captured from the first sample.
- Dependencies/integration: reads live `/proc/iomem`; expects perf `process_event()` dictionaries to contain `sample["phys_addr"]`; plugs into perf via `trace_begin()` and `trace_end()`.
- Risks/study notes: parent lookup assumes indentation in `/proc/iomem` implies a valid previously parsed parent and uses `assert`; `print_memory_type()` mutates parent counts by folding in children, so it is not idempotent; range lookup is linear over indent levels and depends on Python `bisect` with `key=` support.
