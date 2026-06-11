# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/gcycle.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/gcycle.json`
Defines Monaka global/frequency-residency cycle counters: `GCYCLES` at 100MHz, `FL0_GCYCLES` through `FL15_GCYCLES`, plus `RETENTION_GCYCLES` and `RETENTION_COUNT`. These raw counters are useful for DVFS-state residency and low-power-state analysis rather than instruction execution. Risk: they are not directly comparable to `CPU_CYCLES`, and the file does not explain what the 16 frequency levels map to physically.
