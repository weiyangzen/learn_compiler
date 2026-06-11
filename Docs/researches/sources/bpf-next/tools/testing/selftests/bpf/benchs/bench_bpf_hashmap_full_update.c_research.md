# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_bpf_hashmap_full_update.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_bpf_hashmap_full_update.c`
- Purpose/role: benchmark for repeated full-map update loops inside a BPF program.
- Key symbols/deps/risks: loads `bpf_hashmap_full_update_bench.skel.h`, sets `bss->nr_loops`, attaches the benchmark program, pre-fills `hash_map_bench`, and reports per-CPU events/sec from `percpu_time[]`. Integration role is simple trigger-via-syscall plus final time-derived throughput reporting.
