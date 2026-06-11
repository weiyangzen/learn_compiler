# Research: sources/bpf-next/tools/lib/perf/include/perf/bpf_perf.h

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/perf/include/perf/bpf_perf.h`
- Purpose: public definitions for BPF-assisted perf-stat attribute-map bookkeeping.
- Important symbols: `struct perf_event_attr_map_entry`, `BPF_PERF_DEFAULT_ATTR_MAP_PATH`.
- Integration role: describes bpffs-pinned hashmap value format linking a leader program’s `bpf_link` ID with a diff-map ID.
- Study notes: comments explain lifecycle: pinned map stores IDs only, not live references, so actual program lifetime is held by active sessions.
