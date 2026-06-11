# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_htab_mem.sh

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_htab_mem.sh`
- Purpose: wrapper around `htab-mem` that reformats the benchmark’s summary into per-producer throughput plus average/peak memory.
- Important symbols: parsing helpers `htab_mem()`, `summarize_htab_mem()`, `htab_mem_bench()`, and runs for the three named use cases with and without `--preallocated`.
- Dependencies/integration: sources `run_common.sh`, assumes summary fields `per-prod-op`, `memory usage`, and `peak memory usage` exist in the final line.
- Risks/study notes: the header typo `normal bpf ma` is present in the script output. Parsing is regex-based and tightly coupled to exact benchmark print formatting.
