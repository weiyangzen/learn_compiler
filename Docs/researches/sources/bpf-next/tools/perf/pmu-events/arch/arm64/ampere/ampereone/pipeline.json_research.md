# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/pipeline.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/pipeline.json`
Architectural pipeline stall aliases, with `STALL_FRONTEND`, `STALL`, and `STALL_SLOT_FRONTEND` explicitly marked by `Errata AC03_CPU_29`. This file feeds topdown/stall metrics, but the errata note is the key risk: direct use of raw frontend stall counters is discouraged even inside this tree.
