# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_hashmap_full_update_bench.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_hashmap_full_update_bench.c`
Simple benchmark that repeatedly updates `hash_map_bench` via `bpf_loop()` and records elapsed time in `percpu_time`. Key symbols are `MAX_ENTRIES`, `nr_loops`, and `loop_update_callback`; risk is low, but results depend on userspace-configured workload size.
