# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z13/basic.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z13/basic.json`
Purpose: z13 base `CPU-M-CF` counters, structurally the same as z10 basic. Important symbols remain total/problem-state cycles and instructions plus L1 directory-write and penalty counters. Integration role is to supply the denominator and miss-proxy events used by derived metrics. Risks/study notes: even when unchanged, architecture directories keep per-generation copies, so consumers should not assume cross-generation file reuse.
