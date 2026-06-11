# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bloom_filter_map.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bloom_filter_map.c`
Functional bloom-filter test using a direct bloom map `map_bloom` and an `ARRAY_OF_MAPS` wrapper `outer_map`, with `check_elem()` verifying `bpf_map_peek_elem()` over `map_random_data`. Integration role is inner-map and direct-map bloom coverage; `error` bit flags are the only observable output.
