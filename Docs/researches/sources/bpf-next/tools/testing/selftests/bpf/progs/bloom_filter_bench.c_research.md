# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bloom_filter_bench.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bloom_filter_bench.c`
Benchmark fixture for bloom filter, array, and hash maps: drives bulk update/lookup via `bpf_for_each_map_elem`, `bpf_map_push_elem`, `bpf_map_peek_elem`, and mixed bloom+hashmap lookup loops over `rand_vals`. Key knobs are `hashmap_use_bloom`, `count_false_hits`, `value_size`, and `percpu_stats`; risk/study areas are dynamic map sizing from userspace and interpreting hit/drop/false-hit counters correctly.
