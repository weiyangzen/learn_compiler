# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_map_lookup_percpu_elem.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_map_lookup_percpu_elem.c`
Per-CPU element lookup test using `bpf_map_lookup_percpu_elem()` and `bpf_loop()` to aggregate values across CPUs for array, percpu hash, and LRU percpu hash maps. Important symbols are `read_percpu_elem_ctx`, `read_percpu_elem_callback()`, and the three sum globals. It integrates as coverage for indexed per-CPU reads and loop helper interaction.
