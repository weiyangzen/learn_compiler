# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z10/extended.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z10/extended.json`
Purpose: z10 extended cache/TLB/source-location counters. Important symbols add L2/L3/local-memory sourcing distinctions for L1 directory writes, explicit TLB write/miss counters, and `L2C_STORES_SENT`. Integration is as a richer event layer used for memory-topology analysis beyond the basic counters. Risks/study notes: sourcing terminology is topology-specific (`same book`, `remote L2 cache`), so these names are more important than any modern NUMA shorthand.
