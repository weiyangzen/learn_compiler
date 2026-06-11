# Research: sources/bpf-next/tools/perf/tests/shell/stat_bpf_counters.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/stat_bpf_counters.sh`
Validates `perf stat --bpf-counters` and the `b` event modifier by comparing instruction counts against normal counting within a ±20% tolerance. Core helpers are `compare_number`, `check_counts`, `test_bpf_counters`, and `test_bpf_modifier`; workload is `perf test -w sqrtloop`. Dependencies are support for BPF counters and instruction counting. Integration role is correctness coverage for BPF-backed counting paths and modifier parsing. Risk: numeric tolerance is coarse, so it catches gross mismatches rather than tight drift.
