# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z15/basic.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z15/basic.json`
Purpose: z15 base `CPU-M-CF` counters, matching the z14 visible basic set. Important symbols are total/problem-state cycles and instructions plus L1 directory-write and penalty events. Integration role is unchanged: provide the common base names used by derived metrics. Risks/study notes: the stability of these names across generations is intentional and important for metric continuity.
