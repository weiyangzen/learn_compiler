# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/frontend.json

Source group: `group-004516-945d6b1e72ab`
Grouped report: `Docs/researches/groups/group-004516-945d6b1e72ab_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/frontend.json`
- Purpose: front-end PMU event table covering branch resteers, I-cache behavior, DSB/MITE transitions, IDQ delivery, and microcode-sequencer participation.
- Important symbols/config: `BACLEARS.ANY`, `DSB2MITE_SWITCHES.*`, `ICACHE.*`, many `IDQ.*` variants, and `IDQ_UOPS_NOT_DELIVERED.*`; several use `CounterMask`, `Invert`, or `EdgeDetect` to turn the same base event into cycle/occurrence thresholds.
- Dependencies/integration: these names are direct inputs to top-down frontend metrics in `snb-metrics.json`, especially `tma_frontend_bound`, `tma_fetch_latency`, `tma_fetch_bandwidth`, `tma_dsb_switches`, and `tma_ms_switches`.
- Risks/study notes: many `IDQ` aliases share `EventCode 0x79` and differ only by masks/flags, so misreading them is easy. Separate “uops count” events from “cycles with condition” events when studying or debugging formulas.
