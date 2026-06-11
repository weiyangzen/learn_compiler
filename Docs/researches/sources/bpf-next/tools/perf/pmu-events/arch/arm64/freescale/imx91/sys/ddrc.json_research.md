# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx91/sys/ddrc.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx91/sys/ddrc.json`
This is a minimal i.MX91 DDR controller event catalog. The only symbol is `imx91_ddr.cycles` on `Unit: imx9_ddr` with `Compat: imx91`. It integrates mainly as a device-presence marker in this subset; the interesting work moves to the metrics file, which directly references `imx9_ddr0@ddrc_pm_*@` counters not enumerated here.
