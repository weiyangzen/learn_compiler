# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_count.c

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_count.c`
- Purpose: two minimal counter benchmarks that isolate atomic increment contention: `count-global` shares one counter across producers, `count-local` gives each producer its own slot and aggregates at measurement time.
- Important symbols: `count_global_ctx.hits`, `count_local_ctx.hits`, `count_local_setup()`, `count_*_producer()`, `count_*_measure()`, and exported `bench_count_global` / `bench_count_local`.
- Dependencies/integration: relies on `bench.h` for `struct bench`, `struct bench_res`, `env.producer_cnt`, and atomic helpers; plugs into the generic selftest bench runner via the two `const struct bench` descriptors.
- Risks/study notes: the producer loops are intentionally infinite and busy-spin; the comparison mostly measures cache-line contention vs per-thread aggregation overhead, not real work. `count-local` allocates based on producer count and exits hard on OOM.
