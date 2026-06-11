# Research: sources/bpf-next/tools/testing/selftests/bpf/bench.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/bench.c`
- Purpose/role: generic user-space benchmark runner for BPF selftests, handling CLI parsing, benchmark selection, setup, thread creation, sampling, timing, affinity, and final reporting.
- Key symbols/deps/risks: global `env`, `bench`, and `state`; `setup_libbpf()`, `parse_cmdline_args_*()`, `setup_timer()`, `setup_benchmark()`, `collect_measurements()`, and the large `benchs[]` registry drive execution. Risk: benchmarks run until signaled by time or an explicit `bench_force_done()`, so correctness depends on per-benchmark producer loops and measurement hooks.
