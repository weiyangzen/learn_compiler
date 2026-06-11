# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_bpf_loop.sh

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_bpf_loop.sh`
- Purpose: sweeps thread count and loop count for the `bpf-loop` benchmark and prints throughput/latency summaries.
- Important symbols: nested loops over producers `t` and `nr_loops` `i`, `subtitle`, `summarize_ops`.
- Dependencies/integration: sources `run_common.sh`; expects bench summary lines that match the regexes in `ops()`.
- Risks/study notes: this is a reporting harness only; all semantics live in the underlying benchmark and summary parser.
