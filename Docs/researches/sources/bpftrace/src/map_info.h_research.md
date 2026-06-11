# Research: sources/bpftrace/src/map_info.h

Source group: `group-004693-7f4c58ec77f1`
Grouped report: `Docs/researches/groups/group-004693-7f4c58ec77f1_research.md`

## `sources/bpftrace/src/map_info.h`
- Purpose: serializable metadata structs describing map schemas and special aggregate parameters.
- Important symbols: `HistogramArgs`, `LinearHistogramArgs`, `TSeriesArgs`, and `MapInfo` with `detail` as a discriminated variant.
- Dependencies: libbpf `bpf_map_type`, `SizedType`, `TSeriesAggFunc`, cereal serialization.
- Integration role: compact compile/runtime handoff structure for map declaration semantics, backing map type, and aggregate-specific parameters.
- Risks: equality operators are non-`const`, which limits use with const instances/algorithms. Defaults like `-1` encode “unset” semantically and require careful downstream handling.
- Study notes: `is_scalar` is orthogonal to `key_type/value_type` and likely controls printing/storage behavior rather than raw BPF layout.
