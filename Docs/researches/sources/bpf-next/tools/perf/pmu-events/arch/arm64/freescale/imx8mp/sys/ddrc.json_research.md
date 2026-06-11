# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx8mp/sys/ddrc.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx8mp/sys/ddrc.json`
This file declares the base i.MX8MP DDR controller counters. Important symbols are the usual `imx8mp_ddr.cycles`, `.read_cycles`, `.write_cycles`, `.read`, and `.write` bound to `Unit: imx8_ddr` and `Compat: i.MX8MP`. It integrates as raw DDR PMU exposure, though the more interesting consumer in this subset is the metrics file’s direct AXI-ID filtered expressions rather than these named events.
