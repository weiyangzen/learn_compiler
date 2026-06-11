# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_bpf_nop.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_bpf_nop.c`
- Purpose/role: low-level latency benchmark for a near-no-op BPF program using the timing subsystem instead of throughput counters.
- Key symbols/deps/risks: opens `bpf_nop_bench.skel.h`, captures `prog_fd`, initializes `struct bpf_bench_timing` with `BENCH_TIMING_INIT`, calibrates batch size with `bpf_bench_calibrate()`, and runs for a long fixed duration until timing logic stops it. Study note: this benchmark is about ns/op distribution, not ops/sec.
