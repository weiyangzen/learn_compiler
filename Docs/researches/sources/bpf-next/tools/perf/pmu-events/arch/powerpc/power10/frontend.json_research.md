# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/frontend.json

Source group: `group-004451-e858edde4d52`
Grouped report: `Docs/researches/groups/group-004451-e858edde4d52_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/frontend.json`
Defines POWER10 frontend and branch/translation related events, including TLB hit/miss page-size variants, internal-op dispatch, issue cancel/kill, dispatch stall on ITLB miss, flush completion, branch completion/mispredict, and a few vector completion counters. Important symbols are MMCR-controlled demand-vs-prefetch descriptions on many TLB events, plus branch direction-prediction finish events near the end. Dependencies are POWER10 PMU register semantics, especially MMCR1 filtering bits noted in descriptions. Integration role is frontend health and control-flow diagnosis on POWER10. Risks are mixed abstraction levels: TLB, branch, vector completion, and issue-cancel events are in one topical file, so category-based automation may overgeneralize. Study note: many descriptions distinguish “reload,” “hit,” “finished,” and “completed”; on PowerPC those are not interchangeable.
