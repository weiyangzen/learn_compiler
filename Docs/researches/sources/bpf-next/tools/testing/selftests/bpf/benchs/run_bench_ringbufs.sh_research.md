# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_ringbufs.sh

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_ringbufs.sh`
- Purpose: orchestrates many ringbuf/perfbuf benchmark modes: default, sampled, back-to-back, sample-rate sweeps, reserve-vs-output, same-CPU producer/consumer, multi-producer contention, and overwrite producer-only mode.
- Important symbols: `RUN_RB_BENCH="$RUN_BENCH -c1"`, repeated `summarize` calls, and loops over producer counts or batch/sample-rate values.
- Dependencies/integration: sources `run_common.sh`; bench names and CLI flags must match `bench_ringbufs.c`.
- Risks/study notes: because it mixes many incompatible operating modes, it depends heavily on the validation logic in `bench_ringbufs.c` to reject bad combinations.
