# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_bloom_filter_map.sh

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_bloom_filter_map.sh`
- Purpose: shell driver that sweeps value size, thread count, hash count, and entry count for bloom-filter-map benchmarks, then compares hashmap variants with and without bloom filters.
- Important symbols: nested loops over `v`, `t`, `h`, `e`; `summarize`, `summarize_percentage`, and `summarize_total` from `run_common.sh`; `$RUN_BENCH`.
- Dependencies/integration: sources `./benchs/run_common.sh` and expects bench names like `bloom-lookup`, `bloom-update`, `bloom-false-positive`, `hashmap-without-bloom`, `hashmap-with-bloom`.
- Risks/study notes: this is a broad parameter sweep, so runtime can be large. It extracts meaning from the final summary line format emitted by the bench binary.
