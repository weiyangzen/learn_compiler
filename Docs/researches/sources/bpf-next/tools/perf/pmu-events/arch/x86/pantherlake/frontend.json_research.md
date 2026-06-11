# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/frontend.json

Source group: `group-004513-f1a39d0869e1`
Grouped report: `Docs/researches/groups/group-004513-f1a39d0869e1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/frontend.json`
Purpose: PMU catalog for frontend control flow, decode paths, instruction-cache behavior, DSB/MITE/MS delivery, and frontend-retired stall attribution.

Important symbols/configuration: major groups are `BACLEARS.*`, `DECODE.*`, `DSB2MITE_SWITCHES.*`, `FRONTEND_RETIRED.*`, `FRONTEND_RETIRED_SOURCE.*`, `ICACHE*`, `IDQ.*`, `IDQ_BUBBLES.*`, and `MS_DECODED.*`. This file makes heavy use of advanced qualifiers: `MSRIndex`/`MSRValue` for `FRONTEND_RETIRED.*`, `CounterMask`, `EdgeDetect`, and `Invert` for cycle/transition semantics.

Dependencies: depends on Panther Lake frontend PMU support and on perf correctly honoring precise-distribution style MSR filters for `FRONTEND_RETIRED.*`. Unit differences matter: `cpu_atom` uses simpler direct event families, while `cpu_core` exposes richer tagged-retirement and IDQ path accounting.

Integration role: it provides the raw events that underpin frontend-bound analysis, branch resteer diagnostics, I-cache/TLB miss attribution, and DSB vs MITE vs microcode-sequencer studies.

Risks: many `FRONTEND_RETIRED.*` entries share the same visible `EventCode`/`UMask` and differ only by `MSRValue`; consumers that ignore MSR programming will collapse distinct events into one. Some names repeat across units with different semantics, e.g. `BACLEARS.ANY` and `FRONTEND_RETIRED.ITLB_MISS`. `IDQ_BUBBLES.*` mixes slot-oriented and cycle-oriented meanings, so ratios need careful denominator choice.

Study notes: for `cpu_core`, the most informative split is path delivery (`IDQ.*`), starvation/bubbles (`IDQ_BUBBLES.*`), and tagged retired attribution (`FRONTEND_RETIRED.*`). For `cpu_atom`, study `BACLEARS.*`, `ICACHE.*`, and `MS_DECODED.*` together as a simpler frontend pipeline model.
