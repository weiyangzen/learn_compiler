# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/cavium/thunderx2/core-imp-def.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/cavium/thunderx2/core-imp-def.json`
This file is effectively a ThunderX2 support/whitelist list of implementation-defined architectural event names. It contains only `ArchStdEvent` references such as `L1D_CACHE_RD`, `BUS_ACCESS_WR`, and `EXC_TRAP_FIQ`, so it depends entirely on shared event definitions elsewhere for actual encoding and meaning. Its integration role is to advertise which optional standard-style events this core implements; the main risk is that there are no local codes or descriptions here, so readers must resolve names externally.
