# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx94/sys/metrics.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx94/sys/metrics.json`
This large file maps i.MX94 DDR beat filters to bandwidth and per-master traffic metrics. Important configuration is the `imx9_ddr0@eddrtq_pm_rd_beat_filt*` / `...wr_beat_filt...` syntax with `axi_mask` and `axi_id`; it exposes aggregate bandwidth, all-master totals, and many master-specific metrics for A55 cores, M7/M33, PCIe, NPU, USDHC, USB, PXP, DCIF, and others. It integrates as a detailed memory-attribution layer, and the main risks are maintenance/copy errors and formula auditing difficulty; study should also notice that the `lpddr5` and `lpddr4` bandwidth-usage formulas are textually identical despite different labels.
