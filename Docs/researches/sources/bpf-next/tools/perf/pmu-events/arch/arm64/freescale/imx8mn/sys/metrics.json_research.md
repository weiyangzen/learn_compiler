# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx8mn/sys/metrics.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx8mn/sys/metrics.json`
This metrics file converts i.MX8MN DDR cycle events into byte counts. The key detail is the different conversion factor from i.MX8MM/i.MX8MQ: `read_cycles * 4 * 2` and `write_cycles * 4 * 2`, implying a narrower assumed data path. It integrates as board/SoC-specific bandwidth estimation, and the main risk is portability: copying formulas across similar i.MX8 parts would silently produce wrong throughput numbers.
