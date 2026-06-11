# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z13/transaction.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z13/transaction.json`
Purpose: z13 derived metrics file. Important symbols are `MetricName`/`MetricExpr` formulas such as `cpi`, `prbstate`, `l1mp`, source-percentage metrics (`l2p`, `l3p`, `l4lp`, `l4rp`, `memp`), and TLB estimates, all referencing sibling basic/extended event names. Integration role is higher-level perf metric exposure rather than raw PMU programming. Risks/study notes: expressions assume referenced events exist and denominators are nonzero; unlike z16, there are no `has_event()` guards.
