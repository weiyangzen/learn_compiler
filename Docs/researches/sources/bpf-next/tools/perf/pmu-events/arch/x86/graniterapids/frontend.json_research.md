# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/frontend.json

Source group: `group-004486-b9e9f57a598c`
Grouped report: `Docs/researches/groups/group-004486-b9e9f57a598c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/frontend.json`
- Purpose: declarative PMU event table for Granite Rapids front-end behavior in `perf`, covering branch resteers, decode penalties, uop delivery paths, I-cache/ITLB stalls, and retired front-end latency attribution.
- Important symbols/configuration: each object binds an `EventName` to raw programming fields such as `EventCode`, `UMask`, `Counter`, optional `CounterMask`, `EdgeDetect`, `Invert`, and for filtered retired events `MSRIndex`/`MSRValue` (`FRONTEND_RETIRED.*` uses `0x3F7`). Some entries also expose latency metadata (`RetirementLatencyMin/Mean/Max`) that metrics later consume via `:R`.
- Notable families: `BACLEARS.ANY`, `DECODE.LCP`, `DSB2MITE_SWITCHES.PENALTY_CYCLES`, `ICACHE_*`, `IDQ.DSB_*`, `IDQ.MITE_*`, `IDQ.MS_*`, `IDQ_BUBBLES.*`, `IDQ_UOPS_NOT_DELIVERED.*`, and many `FRONTEND_RETIRED.LATENCY_GE_*` thresholds. `IDQ_BUBBLES.*` and `IDQ_UOPS_NOT_DELIVERED.*` are explicitly documented aliases.
- Dependencies/integration: `gnr-metrics.json` directly references many of these names for TMA formulas, especially `tma_fetch_latency`, `tma_dsb_switches`, `tma_lcp`, `tma_icache_misses`, `tma_itlb_misses`, and retired-latency-derived metrics like `FRONTEND_RETIRED.L2_MISS:R`. This file is therefore a prerequisite catalog for frontend metric evaluation.
- Risks/study notes: heavy dependence on exact event naming and alias semantics means renames break formulas silently; MSR-filtered events are hardware-specific and easy to misprogram; several metrics divide by event counts or rely on `:R`, so low-sample/zero-count runs can destabilize interpretation. Study the grouped `IDQ` path split (DSB vs MITE vs MS) first, then the `FRONTEND_RETIRED.*` latency ladder.
