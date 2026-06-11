# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/frontend.json

Source group: `group-004463-d427dd83c955`
Grouped report: `Docs/researches/groups/group-004463-d427dd83c955_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/frontend.json`
Catalogs Arrow Lake frontend PMU events: branch resteers/BACLEARS, decode restrictions, icache/ITLB pressure, DSB/MITE/MS source attribution, and frontend-retired tagging events. It covers all three unit types but the richest topdown-style tagging appears on `cpu_core`.

Important symbols/configuration include `BACLEARS.*`, `DECODE.*`, `DSB2MITE_SWITCHES.*`, `IDQ.*`, `IDQ_BUBBLES.*`, `ICACHE*`, `MS_DECODED.*`, and the large `FRONTEND_RETIRED.*` family. The `FRONTEND_RETIRED.*` core events are notable because many require `MSRIndex 0x3F7` with distinct `MSRValue` filters, making them more like parameterized PEBS/PDIST selectors than plain event+umask pairs. `CounterMask`, `EdgeDetect`, and `Invert` are also used here for cycle-threshold and transition-style measurements.

Integration role: this file underpins symbolic perf access to frontend bottleneck analysis and topdown “frontend bound” drilldown, especially by distinguishing fetch bandwidth, fetch latency, DSB misses, icache misses, ITLB/STLB misses, and microcode-sequencer flows.

Risks are high because names are overloaded across units and some atom/lowpower events are “tagged retired instructions” while core events are true PDIST-filtered retired subsets; a tool that assumes identical semantics from identical names would misreport. Study notes: read this file in layers: resteer causes (`BACLEARS`, unknown branches), delivery source (`IDQ.*`, `DSB2MITE_SWITCHES`), starvation (`IDQ_BUBBLES.*`), then retired attribution (`FRONTEND_RETIRED*` and `FRONTEND_RETIRED_SOURCE.*`).
