# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/thead/yitian710/sys/metrics.json

Source group: `group-004451-e858edde4d52`
Grouped report: `Docs/researches/groups/group-004451-e858edde4d52_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/thead/yitian710/sys/metrics.json`
Adds two derived metrics for the `ali_drw` PMU: read and write bandwidth in MB/s. Important expressions are `hif_rd * 64 / 1e6 / duration_time` and `(hif_wr + hif_rmw) * 64 / 1e6 / duration_time`, which encode the 64-byte transfer granularity documented in `ali_drw.json`. Dependencies are the presence of `hif_rd`, `hif_wr`, `hif_rmw`, and tool event `duration_time`. Integration role is giving perf ready-made DRAM throughput numbers instead of raw transaction counts. Risk is hidden unit sensitivity: if future hardware changes transfer size semantics, the hardcoded `64` would become wrong. Study note: write bandwidth intentionally treats read-modify-write as write traffic.
