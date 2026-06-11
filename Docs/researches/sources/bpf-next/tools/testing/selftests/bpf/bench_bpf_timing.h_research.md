# Research: sources/bpf-next/tools/testing/selftests/bpf/bench_bpf_timing.h

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/bench_bpf_timing.h`
- Purpose/role: interface and state carrier for latency-style BPF benchmark timing, where BPF programs record per-CPU timing samples into BSS arrays.
- Key symbols/deps/risks: `struct bpf_bench_timing` tracks sample pointers, per-CPU indices, batch-iteration tuning, warmup, and machine-readable output; `BENCH_TIMING_INIT` wires a skeleton’s BSS into the struct. Integration role is specialized support for microbenchmarks like `bpf-nop`.
