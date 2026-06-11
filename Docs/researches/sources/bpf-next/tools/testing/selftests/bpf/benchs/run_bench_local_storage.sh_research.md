# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_local_storage.sh

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_local_storage.sh`
- Purpose: runs the local-storage cache benchmarks across selected hashmap key counts and local-storage map counts.
- Important symbols: “Hashmap Control” and “Local Storage” sections, `summarize_local_storage`, direct `./bench` invocations rather than `$RUN_BENCH`.
- Dependencies/integration: sources `run_common.sh` only for formatting helpers.
- Risks/study notes: because it calls `./bench` directly, warmup/duration defaults may differ from the `RUN_BENCH` convention used elsewhere.
