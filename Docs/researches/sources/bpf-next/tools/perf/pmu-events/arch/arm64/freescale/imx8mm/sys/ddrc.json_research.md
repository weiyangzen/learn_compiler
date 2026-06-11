# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx8mm/sys/ddrc.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx8mm/sys/ddrc.json`
This file defines the basic i.MX8MM DDR controller PMU event set. Key symbols are `imx8mm_ddr.cycles`, `.read_cycles`, `.write_cycles`, `.read`, and `.write`, all bound to `Unit: imx8_ddr` and `Compat: i.MX8MM`. It integrates as the raw counter source for the matching metrics file; the main risk is that the schema is minimal, so byte-rate interpretation depends on external formula assumptions rather than event descriptions alone.
