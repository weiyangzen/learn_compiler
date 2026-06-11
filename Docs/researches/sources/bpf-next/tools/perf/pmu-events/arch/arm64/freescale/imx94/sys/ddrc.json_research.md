# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx94/sys/ddrc.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx94/sys/ddrc.json`
This file is the i.MX94 raw DDR registration point and only exposes `imx94_ddr.cycles`. It tags the PMU as `Unit: imx9_ddr` with `Compat: imx94`. Its role is mostly to anchor the much larger metrics catalog that uses direct filtered DDR beat counters.
