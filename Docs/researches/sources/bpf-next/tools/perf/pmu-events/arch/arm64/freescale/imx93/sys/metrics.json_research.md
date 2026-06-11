# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx93/sys/metrics.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx93/sys/metrics.json`
This file defines i.MX93 DDR bandwidth/utilization formulas using the same `ddrc_pm_*` style as i.MX91. Important symbols are `imx93_bandwidth_usage.lpddr4x`, `imx93_ddr_read.all`, and `imx93_ddr_write.all`, with normalization against `3733 * 1000000 * 2`. It integrates as SoC/board-specific interpretation logic; main risks are the hard-coded LPDDR rate and the subtraction-based write formula.
