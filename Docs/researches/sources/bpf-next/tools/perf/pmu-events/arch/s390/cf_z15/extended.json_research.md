# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z15/extended.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z15/extended.json`
Purpose: z15 extended table with TLB2, source-topology, transactional execution, decimal, deflate, and related advanced counters. Important symbols mostly track z14, with added deflate counters (`DFLT_ACCESS`, `DFLT_CYCLES`, `DFLT_CC`, `DFLT_CCFINISH`) alongside the same cache-source and transaction families. Integration supports both raw perf events and the z15 transaction metrics. Risks/study notes: this is a broad mixed-purpose table; when studying it, grouping by subsystem is essential.
