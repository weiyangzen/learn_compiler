# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_bpf_loop.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_bpf_loop.c`
- Purpose/role: throughput benchmark for the `bpf_loop` helper.
- Key symbols/deps/risks: single runtime knob `nr_loops`; `setup()` opens/loads `bpf_loop_bench.skel.h`, attaches the benchmark program, and writes `bss->nr_loops`; producer triggers via `getpgid` syscall, while `measure()` drains `bss->hits`. Integration role is a minimal helper-focused microbenchmark.
