# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/inner_array_lookup.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/inner_array_lookup.c`
Purpose: nested map lookup smoke test for `HASH_OF_MAPS` containing an inner array map. Important symbols are `inner_map1`, `outer_map1`, and `handle__sys_enter()` performing outer lookup then inner lookup/update; integration is straightforward nested-map access validation.
