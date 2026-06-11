# Research: sources/bpf-next/tools/perf/util/bpf-trace-summary.c

Source group: `group-004546-f1285e6392cc`
Grouped report: `Docs/researches/groups/group-004546-f1285e6392cc_research.md`

## `sources/bpf-next/tools/perf/util/bpf-trace-summary.c`
- Purpose: collects syscall timing summaries via an attached BPF skeleton and prints aggregated stats by CPU, thread, or cgroup.
- Important symbols: global `skel` and `cgroups`; lifecycle functions `trace_prepare_bpf_summary()`, `trace_start_bpf_summary()`, `trace_end_bpf_summary()`, `trace_cleanup_bpf_summary()`; aggregation helpers `update_*_stats()` and printers `print_*_stats()`.
- Dependencies: depends on the `syscall_summary_bpf` skeleton, perf trace mode enums, cgroup helpers, syscall name tables, a hashmap utility, and Linux time conversions.
- Integration role: provides the summary backend for a trace mode that wants aggregate syscall latency/error stats rather than per-event streaming output.
- Risks: global singleton state means only one active summary context is assumed; cgroup mode depends on cgroup discovery having succeeded; `rel_stddev()` divides by the computed average, so zero-time edge cases would be numerically awkward.
- Study notes: the BPF map stores raw per-key syscall stats; userspace reshapes that into `syscall_data` arrays and sorts by `total_time` before printing.
