# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z17/transaction.json

Source group: `group-004456-dfbff9d613f4`
Grouped report: `Docs/researches/groups/group-004456-dfbff9d613f4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z17/transaction.json`
- Purpose and symbols: Metric definitions for z17 transactions, CPI, cache-source percentages, and TLB-derived estimates. Important symbols are `MetricName`, `MetricExpr`, and conditional guards like `if has_event(...) else 0`.
- Dependencies and integration: Expressions consume baseline events (`CPU_CYCLES`, `INSTRUCTIONS`, `L1*`) plus z17 extended events (`TX_*`, `DCW_*`, `ICW_*`, `IDCW_*`, `DTLB2_*`, `ITLB2_*`, `L1C_TLB2_MISSES`). This file is the visible bridge from raw event tables to user-facing derived metrics in perf.
- Risks and study notes: `has_event` guards reduce hard failures when a platform lacks an event, but they do not prevent divide-by-zero if denominator events exist and count zero. The cache-source metrics encode a source taxonomy specific to z17 naming, so they are not portable to older s390 files. `finite_cpi`, `est_cpi`, and `tlb_*` are estimators, not direct hardware measures.
