# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx8mm/sys/metrics.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx8mm/sys/metrics.json`
This file derives DDR byte counts for i.MX8MM from cycle-based DDR events. Important symbols are `imx8mm_ddr_read.all` and `imx8mm_ddr_write.all`, both using `read_cycles`/`write_cycles * 4 * 4` with `ScaleUnit` in KB. It integrates as a simple bandwidth-estimation layer over `ddrc.json`; the main study risk is hard-coded conversion factors, which encode bus-width/beat assumptions that must match the SoC memory interface.
