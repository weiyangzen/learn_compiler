# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/frontend.json

Source group: `group-004479-afb760e84d12`
Grouped report: `Docs/researches/groups/group-004479-afb760e84d12_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/frontend.json`
- Purpose: raw frontend/fetch/decode PMU events for branch resteers, decode penalties, DSB/MITE/MS delivery, instruction-cache stalls, and retired-instruction-attributed frontend starvation.
- Important symbols/configuration: core event families are `BACLEARS.ANY`, `DECODE.{LCP,MS_BUSY}`, `DSB2MITE_SWITCHES.PENALTY_CYCLES`, `FRONTEND_RETIRED.*`, `ICACHE_DATA.*`, `ICACHE_TAG.*`, `IDQ.{DSB_*,MITE_*,MS_*}`, and `IDQ_BUBBLES.*`/`IDQ_UOPS_NOT_DELIVERED.*`. Several `FRONTEND_RETIRED.*` entries are programmed through `MSRIndex: 0x3F7` with different `MSRValue`s, which is the key binary-tooling detail in this file.
- Dependencies: `emr-metrics.json` builds many TMA frontend nodes from these names, including `tma_fetch_latency`, `tma_fetch_bandwidth`, `tma_branch_resteers`, `tma_dsb`, `tma_mite`, `tma_ms`, `tma_dsb_switches`, `tma_icache_misses`, `tma_itlb_misses`, `tma_lcp`, `tma_unknown_branches`, and numerous `tma_info_frontend_*` helpers.
- Integration role: this file provides both direct cycle/uop counters and “retired-after-starvation” attribution events. The latter let higher-level metrics reason about exposed frontend stalls instead of raw fetch-side activity alone.
- Risks: the file contains explicit aliases (`IDQ_BUBBLES.*` vs `IDQ_UOPS_NOT_DELIVERED.*`), so naive aggregation can double count semantically identical events. Some events use `Invert`, `EdgeDetect`, or `CounterMask`, which changes meaning substantially despite sharing `EventCode`/`UMask`. `FRONTEND_RETIRED.*` entries all reuse the same base event and differ only by MSR programming, so tooling must preserve the MSR tuple exactly.
- Study notes: separate the file into three useful clusters: fetch disruption (`BACLEARS`, `ICACHE_*`, `DECODE.LCP`, `FRONTEND_RETIRED.*`), pipeline-source selection (`IDQ.DSB_*`, `IDQ.MITE_*`, `IDQ.MS_*`, `DSB2MITE_SWITCHES`), and frontend undersupply (`IDQ_BUBBLES` / `IDQ_UOPS_NOT_DELIVERED`). That matches how the TMA formulas consume it.
