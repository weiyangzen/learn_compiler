# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx8mq/sys/metrics.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx8mq/sys/metrics.json`
This file computes i.MX8MQ aggregate DDR read/write bytes from `read_cycles` and `write_cycles`. Important symbols are `imx8mq_ddr_read.all` and `imx8mq_ddr_write.all`, both using the `* 4 * 4` conversion seen on i.MX8MM. It integrates as a simple derived-bandwidth layer, with the same risk as neighboring files: the formula bakes in data-path assumptions rather than discovering them.
