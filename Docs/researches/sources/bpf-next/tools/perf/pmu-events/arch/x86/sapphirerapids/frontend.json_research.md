# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/frontend.json

Source group: `group-004517-2f77bd2e931c`
Grouped report: `Docs/researches/groups/group-004517-2f77bd2e931c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/frontend.json`
- Purpose: front-end fetch/decode delivery event catalog for branch resteers, decode penalties, cache/TLB misses, DSB/MITE/MS path usage, and IDQ delivery gaps.
- Important symbols/config: `BACLEARS.ANY`, `DECODE.*`, `DSB2MITE_SWITCHES.*`, `FRONTEND_RETIRED.*`, `ICACHE_*`, `IDQ.*`, `IDQ_BUBBLES.*`, and `IDQ_UOPS_NOT_DELIVERED.*`; `FRONTEND_RETIRED.*` events rely on `MSRIndex 0x3F7` plus `MSRValue` filters.
- Dependencies/integration: this file mixes simple core events with filtered precise-distribution style retired events; latency-threshold variants (`LATENCY_GE_*`) form a frontend-stall ladder and likely feed top-down metrics/grouping from `metricgroups.json`.
- Risks: aliases between `IDQ_BUBBLES.*` and `IDQ_UOPS_NOT_DELIVERED.*` can double-count conceptually if both are used; `CounterMask`+`Invert` semantics are non-obvious and easy to misprogram; some events are about cycles, others retired instructions after a condition.
- Study notes: study in pipeline order: branch resteer -> decode source (DSB/MITE/MS) -> i-cache/iTLB misses -> delivery shortfall; the `FRONTEND_RETIRED` family is especially useful because it ties observed retirement to earlier front-end starvation.
