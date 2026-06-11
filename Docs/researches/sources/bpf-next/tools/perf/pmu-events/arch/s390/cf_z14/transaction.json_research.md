# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z14/transaction.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z14/transaction.json`
Purpose: z14 derived metrics over the basic and extended z14 event names. Important symbols mirror z13’s metric set but substitute z14’s `DTLB2_*`, `ITLB2_*`, and new source-location event names. Integration is perf metric generation. Risks/study notes: formulas still have no explicit guards for missing events or zero denominators, so robustness depends on perf’s runtime handling.
