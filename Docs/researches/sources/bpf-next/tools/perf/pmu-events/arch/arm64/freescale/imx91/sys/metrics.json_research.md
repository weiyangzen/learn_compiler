# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx91/sys/metrics.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx91/sys/metrics.json`
This file derives i.MX91 DDR bandwidth and utilization from raw `ddrc_pm_*` counters. Important symbols are `imx91_bandwidth_usage.lpddr4`, `imx91_ddr_read.all`, and `imx91_ddr_write.all`; the formulas combine multiple PM counters, use `duration_time`, and normalize against `2400 * 1000000 * 2`. It integrates as a board-specific utilization model, and the main risks are formula opacity and sign sensitivity because write bytes are derived by subtracting several counters.
