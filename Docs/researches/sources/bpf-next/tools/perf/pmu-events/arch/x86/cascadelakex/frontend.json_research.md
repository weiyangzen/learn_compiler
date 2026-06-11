# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/frontend.json

Source group: `group-004474-c573a2200c41`
Grouped report: `Docs/researches/groups/group-004474-c573a2200c41_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/frontend.json`

- Purpose: defines front-end/fetch/decode PMU events for branch resteers, decode-path switching, I-cache/iTLB misses, microcode-sequencer delivery, and front-end starvation.
- Important symbols/configuration: major families are `BACLEARS.*`, `DECODE.LCP`, `DSB2MITE_SWITCHES.*`, `FRONTEND_RETIRED.*`, `ICACHE_*`, `IDQ.*`, and `IDQ_UOPS_NOT_DELIVERED.*`. Several events use advanced programming fields such as `MSRIndex`, `MSRValue`, `PEBS`, `CounterMask`, `EdgeDetect`, and `Invert`.
- Dependencies: these are core PMU events scheduled on counters `0-3`; the `FRONTEND_RETIRED.*` family additionally depends on precise MSR configuration and PEBS support. Many `clx-metrics.json` TMA nodes directly reference these symbols, especially `tma_fetch_latency`, `tma_dsb`, `tma_mite`, `tma_branch_resteers`, `tma_icache_misses`, `tma_itlb_misses`, and DSB/MS switch cost metrics.
- Integration role: this file is the raw event substrate for CLX front-end Topdown analysis. It supplies both direct stall-like counters and retired-instruction classifiers used to reconstruct front-end bottlenecks.
- Risks: aliases can obscure semantics (`DECODE.LCP` vs `ILD_STALL.LCP`, `ICACHE_TAG.STALLS` vs `ICACHE_64B.IFTAG_STALL`, `IDQ.DSB_CYCLES_OK` vs `IDQ.ALL_DSB_CYCLES_4_UOPS`). `FRONTEND_RETIRED.LATENCY_GE_*` counts retired instructions observed after starvation intervals, not the stall cycles themselves, so misuse in downstream formulas would be easy. `EdgeDetect`, `Invert`, and `CounterMask` materially change meaning and must not be dropped by tooling.
- Study notes: the cleanest mental model is by pipeline stage: branch prediction (`BACLEARS`), decode path selection (`DSB2MITE_SWITCHES`, `IDQ.MITE_*`, `IDQ.DSB_*`, `IDQ.MS_*`), cache/TLB fetch (`ICACHE_*`, `FRONTEND_RETIRED.*MISS`), then delivery shortfall (`IDQ_UOPS_NOT_DELIVERED.*`).
