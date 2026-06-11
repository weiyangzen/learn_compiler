# Research: sources/bpf-next/arch/arm/mach-imx/mmdc.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-imx/mmdc.c`
- DDR-controller support plus optional `perf` PMU for i.MX6 MMDC. `imx_mmdc_probe()` enables the IPG clock, maps MMDC registers, captures global `ddr_type` from `MMDC_MDMISC`, enables automatic power saving via `MMDC_MAPSR`, and conditionally registers a PMU.
- Important symbols: `struct mmdc_pmu`, fixed counter IDs `TOTAL_CYCLES`..`WRITE_BYTES`, sysfs event/format attrs, `imx_mmdc_get_ddr_type()`. Dependencies are DT compatibles `fsl,imx6q-mmdc` / `fsl,imx6qp-mmdc`, perf core, hrtimer polling, CPU hotplug, and clocks. Risks/study notes: PMU is polling-only because hardware exposes no IRQ; `ddr_type` is a file-global singleton; PMU behavior differs by `MMDC_FLAG_PROFILE_SEL`; PM code in `pm-imx6.c` consumes `imx_mmdc_get_ddr_type()`.
