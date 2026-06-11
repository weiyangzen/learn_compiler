# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx8mn/sys/ddrc.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx8mn/sys/ddrc.json`
This is the i.MX8MN raw DDR event catalog, structurally matching the i.MX8MM file. It exposes `cycles`, `read_cycles`, `write_cycles`, `read`, and `write` under `Unit: imx8_ddr` with `Compat: i.MX8MN`. Its role is to provide the underlying counters for the companion metrics, and the main risk is again that semantics are intentionally sparse and rely on perf-side unit handling.
