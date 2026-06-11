# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/memory.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/memory.json`
This file is a single-purpose A64FX memory-energy event catalog. The only symbol is `EA_MEMORY` (`0x3E8`), described as CMG local-memory energy consumption per cycle. It integrates as an energy/efficiency signal rather than a traffic counter, and the main study note is that it needs cycle normalization or workload context to be meaningful.
