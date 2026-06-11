# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z14/basic.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z14/basic.json`
Purpose: z14 base `CPU-M-CF` counters, reduced in this file to total/problem-state cycles and instructions plus top-level L1 directory write and penalty counters. Important symbols are identical to prior basic files where present. Integration remains foundational for derived metrics. Risks/study notes: fewer basic counters are visible than in z13’s extended ecosystem, so the full model is intentionally spread across files.
