# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/general.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/general.json`
Declares the two baseline architected counters `CPU_CYCLES` and `CNT_CYCLES` with Monaka-local descriptions. This file supplies common denominators for metrics and ties Monaka into the standard ARM cycle vocabulary. Study note: the distinction between core-clock cycles and constant-frequency system-counter cycles matters for any throughput or residency metric.
