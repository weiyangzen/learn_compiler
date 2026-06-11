# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/bus.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/bus.json`
This file defines Neoverse V3 external-bus traffic counters. Important symbols are the standard bus events `BUS_ACCESS`, `BUS_CYCLES`, `BUS_ACCESS_RD`, and `BUS_ACCESS_WR`; notably `BUS_CYCLES` is documented as effectively duplicating `CPU_CYCLES`. It integrates as the system-facing traffic slice of the PMU catalog, and the main risk is interpretation: counts are per data beat, include snoops/snoop responses, and are therefore not a simple proxy for instruction-level memory operations.
