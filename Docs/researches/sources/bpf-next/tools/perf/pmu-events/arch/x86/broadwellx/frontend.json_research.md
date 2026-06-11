# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/frontend.json

Source group: `group-004470-8a529cd73520`
Grouped report: `Docs/researches/groups/group-004470-8a529cd73520_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/frontend.json`
Purpose: Raw front-end event definitions for branch resteers, icache behavior, DSB/MITE/MS delivery, and front-end underdelivery.

Important symbols/configuration:
- Branch/front-end control: `BACLEARS.ANY`, `DSB2MITE_SWITCHES.PENALTY_CYCLES`.
- I-cache: `ICACHE.HIT`, `ICACHE.MISSES`, `ICACHE.IFDATA_STALL`.
- Delivery-path accounting: `IDQ.DSB_*`, `IDQ.MITE_*`, `IDQ.MS_*`, `IDQ.EMPTY`.
- Front-end starvation signal: `IDQ_UOPS_NOT_DELIVERED.*`, including `CORE`, `CYCLES_0_UOPS_DELIV.CORE`, and “FE was OK” inverted form.
- Uses `CounterMask`, `EdgeDetect`, and sometimes semantically overloaded `UMask` families.

Dependencies:
- TMA frontend metrics in `bdx-metrics.json` depend directly on these names: `tma_frontend_bound`, `tma_fetch_latency`, `tma_fetch_bandwidth`, `tma_dsb`, `tma_mite`, `tma_dsb_switches`, `tma_ms_switches`, `tma_lcp`, `tma_branch_resteers`, `tma_unknown_branches`.

Integration role:
- Supplies the front-end path decomposition necessary for Topdown analysis: how much work came from DSB vs MITE vs MS, and where fetch/decode bandwidth or latency is lost.

Risks:
- Several events count delivery to IDQ while allowing bypass semantics, so they are not pure “decoder only” counts.
- `IDQ_UOPS_NOT_DELIVERED` semantics are conditional on backend not being stalled; misreading them as absolute front-end failure is risky.
- Edge-triggered events (`IDQ.MS_SWITCHES`) measure transitions, not sustained occupancy.

Study notes:
- Read these as path and starvation instrumentation, not simply branch metrics.
- The DSB/MITE/MS split is central to understanding many `tma_*` frontend submetrics.
