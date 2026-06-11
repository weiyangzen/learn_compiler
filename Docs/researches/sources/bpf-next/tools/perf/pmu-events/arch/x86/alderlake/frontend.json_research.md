# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/frontend.json

Source group: `group-004458-c0c3f9c18b97`
Grouped report: `Docs/researches/groups/group-004458-c0c3f9c18b97_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/frontend.json`
- Purpose: frontend fetch/decode/IDQ/DSB/MITE event catalog for Alder Lake, describing branch resteers, decode stalls, icache pressure, and precise retired indicators of frontend starvation.
- Important symbols/configuration: key families are `BACLEARS.*`, `DECODE.*`, `DSB2MITE_SWITCHES.*`, `FRONTEND_RETIRED.*`, `ICACHE*`, `IDQ.*`, and `IDQ_UOPS_NOT_DELIVERED.*`/`IDQ_BUBBLES.*`. Precise retired events are parameterized with `MSRIndex: 0x3F7` and specific `MSRValue` thresholds/filters.
- Dependencies: `FRONTEND_RETIRED.*` depends on programmable filter MSRs, and core-only IDQ metrics depend on mask semantics like `CounterMask`, `Invert`, and `EdgeDetect`. Atom/frontend and core/frontend coverage are different rather than parallel.
- Integration role: this file provides the raw signals behind fetch-bandwidth and fetch-latency analyses, especially DSB vs MITE behavior and instruction-cache/TLB miss attribution.
- Risks: several event pairs are aliases under different names (`IDQ_BUBBLES.*` and `IDQ_UOPS_NOT_DELIVERED.*`), so naive aggregation can double-count. `FRONTEND_RETIRED.LATENCY_GE_*` events are post-stall retired-instruction markers, not direct cycle counters. Mixed “stall cycles” and “retired instructions that saw a stall” semantics need careful separation.
- Study notes: the file is easiest to read as four blocks: branch resteer (`BACLEARS`), decode-path source selection (`DSB/MITE/MS/IDQ`), cache/TLB stall causes (`ICACHE*`, `FRONTEND_RETIRED.*MISS`), and bubble/not-delivered accounting (`IDQ_*`). The `MSRValue` progression in `LATENCY_GE_*` shows threshold encoding rather than separate hardware events.
