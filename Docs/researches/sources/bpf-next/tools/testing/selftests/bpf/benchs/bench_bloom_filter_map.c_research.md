# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_bloom_filter_map.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_bloom_filter_map.c`
- Purpose/role: benchmark suite for bloom-filter maps and bloom-assisted hashmap lookup/update/false-positive behavior.
- Key symbols/deps/risks: `args` configures entries/hash functions/value size; `setup_skeleton()` sizes maps and loads `bloom_filter_bench.skel.h`; `populate_maps()` fills maps with random values; benchmark variants differ only in skeleton flags and attached program (`bloom_lookup`, `bloom_update`, `bloom_hashmap_lookup`). Risk: map population and statistic collection rely on BSS/shared-memory coordination plus per-CPU counters.
