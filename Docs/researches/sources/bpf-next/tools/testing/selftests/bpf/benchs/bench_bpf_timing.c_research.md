# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_bpf_timing.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_bpf_timing.c`
- Purpose/role: implementation of BPF timing sample collection, outlier filtering, statistics, reporting, and batch-size calibration.
- Key symbols/deps/risks: `collect_samples()` flattens per-CPU BSS timing buffers; `filter_outliers_iqr()` trims extremes; `compute_stats()` derives min/max/median/p99/mean/stddev; `bpf_bench_timing_measure()` controls warmup and completion; `bpf_bench_calibrate()` estimates a batch size targeting about 10 ms and checks linearity with a 2N/N ratio. Risk: results depend on accurate skeleton BSS layout and can still be noisy enough to trigger only a warning, not failure.
