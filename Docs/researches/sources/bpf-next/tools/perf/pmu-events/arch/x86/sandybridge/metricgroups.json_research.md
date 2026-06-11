# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/metricgroups.json

Source group: `group-004516-945d6b1e72ab`
Grouped report: `Docs/researches/groups/group-004516-945d6b1e72ab_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/metricgroups.json`
- Purpose: string taxonomy for metric grouping, mostly mapping group identifiers to short descriptions.
- Important symbols/config: includes generic presentation groups (`Power`, `Frontend`, `MemoryBW`), top-down hierarchy labels (`TopdownL1`..`TopdownL6`, `tma_L*_group`), and issue-focused buckets like `tma_issueFB`, `tma_issueMC`, `tma_issueTLB`.
- Dependencies/integration: referenced by `MetricGroup` fields in `snb-metrics.json`; this file carries naming/organization metadata rather than formulas.
- Risks/study notes: it does not validate semantics, only labels them, so stale or duplicated group names can silently fragment UI/reporting. Read it as the controlled vocabulary for metric presentation.
