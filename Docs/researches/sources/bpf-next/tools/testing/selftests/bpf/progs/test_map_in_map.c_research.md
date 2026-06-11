# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_map_in_map.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_map_in_map.c`
Map-in-map selftest covering `ARRAY_OF_MAPS`, `HASH_OF_MAPS`, and inner `PERF_EVENT_ARRAY` maps. `xdp_mimtest0()` looks up inner maps, updates them, and checks value round-trips. Integration-wise it verifies inner-map descriptors and runtime lookup/use semantics.
