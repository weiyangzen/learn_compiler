# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx95/sys/metrics.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx95/sys/metrics.json`
This is the most extensive DDR attribution file in the subset, defining i.MX95 utilization plus many filtered read/write metrics for cores and subsystems. Important patterns are the `eddrtq_pm_rd_beat_filt*` / `wr_beat_filt` expressions, split metrics such as `imx95_ddr_write.a55_all_1/_2`, `camera_all_*`, and `disp_all_*`, and bandwidth normalization for LPDDR5 vs LPDDR4x. It integrates as a high-granularity DDR traffic map, and the main risks are visible copy/paste defects and consumer complexity: for example the “jpeg encoder read” entry reuses `MetricName: imx95_ddr_read.jpeg_dec`, and several aggregates are intentionally split into multiple metrics that a caller must sum manually.
