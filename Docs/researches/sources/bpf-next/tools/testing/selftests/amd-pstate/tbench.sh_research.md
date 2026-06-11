# Research: sources/bpf-next/tools/testing/selftests/amd-pstate/tbench.sh

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/amd-pstate/tbench.sh`
Purpose: shell pipeline for `tbench` governor comparisons with tracer/perf collection and CSV/plot generation. Important symbols mirror the gitsource flow: `run_tbench()`, `parse_tbench()`, `gather_tbench()`, `calc_comp_tbench()`, and `plot_png_tbench()`, plus `tbench_governors`. Integration role: performance-oriented benchmark stage called from `run.sh`, reusing shared governor-management and tracer infrastructure. Study note: performance-per-watt is computed from throughput and energy totals, so the CSV encodes both raw and derived metrics for later comparison.
