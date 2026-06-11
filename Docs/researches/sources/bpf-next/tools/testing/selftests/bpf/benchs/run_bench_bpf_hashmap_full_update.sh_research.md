# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_bpf_hashmap_full_update.sh

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_bpf_hashmap_full_update.sh`
- Purpose: minimal wrapper that runs `bpf-hashmap-full-update` with producer count set to “CPU count minus one”.
- Important symbols: `nr_threads=\`expr ...\``, `$RUN_BENCH -p $nr_threads bpf-hashmap-full-update`.
- Dependencies/integration: sources `run_common.sh` for `RUN_BENCH`.
- Risks/study notes: CPU counting parses `/proc/cpuinfo`, so it is Linux-specific and slightly brittle. There is no extra formatting beyond printing the raw benchmark summary.
