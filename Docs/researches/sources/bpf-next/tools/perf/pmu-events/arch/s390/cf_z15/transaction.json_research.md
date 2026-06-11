# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z15/transaction.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z15/transaction.json`
Purpose: z15 derived metric formulas, structurally the same as z14. Important symbols are the same `MetricName`s and `MetricExpr`s for CPI, problem-state ratio, cache-source percentages, finite/infinite CPI estimates, and TLB estimates. Integration is metric-level perf exposure. Risks/study notes: formulas still assume event presence and valid denominators; no conditional guards are present.
