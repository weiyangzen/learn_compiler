# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/frontend.json

Source group: `group-004493-66af7ff00741`
Grouped report: `Docs/researches/groups/group-004493-66af7ff00741_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/frontend.json`
- Purpose: declarative Ice Lake front-end PMU event table for `perf`, covering branch resteers, decode-path behavior, I-cache/iTLB stalls, DSB/MITE/MS delivery, and retired front-end starvation diagnostics.
- Important symbols: `BACLEARS.ANY`, `DECODE.LCP`/`ILD_STALL.LCP` alias pair, `DSB2MITE_SWITCHES.{COUNT,PENALTY_CYCLES}`, `FRONTEND_RETIRED.*` with `MSRIndex: 0x3F7` selector values, `ICACHE_*` alias pairs, `IDQ.{DSB,MITE,MS}_*`, and `IDQ_UOPS_NOT_DELIVERED.*`.
- Dependencies: `icl-metrics.json` directly builds fetch-latency/bandwidth metrics from these names, especially `tma_dsb_switches`, `tma_fetch_latency`, `tma_icache_misses`, `tma_itlb_misses`, `tma_lcp`, `tma_ms_switches`, and `tma_unknown_branches`.
- Integration role: this is source-of-truth event metadata for perf’s x86 Ice Lake PMU database; fields like `CounterMask`, `EdgeDetect`, `Invert`, `MSRIndex`, and `MSRValue` encode the exact hardware programming needed for derived metrics and sampling presets.
- Risks: multiple alias events must stay semantically identical; `FRONTEND_RETIRED.*` entries depend on auxiliary MSR programming and are easy to misuse if tooling ignores selector state; some events count cycles, some transitions, some retired instructions, so mixing them in formulas requires domain discipline.
- Study notes: the file cleanly separates speculative path events (`BACLEARS`, `DSB2MITE_SWITCHES`, `IDQ.*`) from retired-path diagnosis (`FRONTEND_RETIRED.*`), which is useful when tracing whether a front-end problem is transient speculation noise or user-visible stall exposure.
