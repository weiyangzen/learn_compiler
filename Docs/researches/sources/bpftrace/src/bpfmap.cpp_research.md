# Research: sources/bpftrace/src/bpfmap.cpp

Source group: `group-004691-b2c47bf976bb`
Grouped report: `Docs/researches/groups/group-004691-b2c47bf976bb_research.md`

## `sources/bpftrace/src/bpfmap.cpp`
- Purpose: libbpf map wrapper plus helpers for map-type classification and data extraction for printing/statistics.
- Important symbols:
  - `BPF_MAP_TYPES` string-to-kind table.
  - `BpfMap` methods: `collect_keys`, `zero_out`, `clear`, `update_elem`, `lookup_elem`, `resize`, `collect_elements`, `collect_histogram_data`, `collect_tseries_data`.
  - Map kind helpers: `to_string(MapType)`, `get_bpf_map_type(...)`, `get_bpf_map_type_str`, `add_bpf_map_types_hint`, `bpf_map_types_compatible`.
- Dependencies: libbpf map syscalls, `MapInfo`, `OpaqueValue`, histogram/tseries reducers.
- Integration role:
  - Runtime container for normal and internal maps.
  - Knows how to interpret special aggregate map layouts for histograms and time series.
- Risks:
  - Collection walks live kernel maps and tolerates `-ENOENT` races between key enumeration and lookup.
  - Histogram/tseries decoding assumes exact packed key/value layouts from codegen and `MapInfo`.
