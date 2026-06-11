# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/frontend.json

Source group: `group-004498-5d7a2848e70c`
Grouped report: `Docs/researches/groups/group-004498-5d7a2848e70c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/frontend.json`
- Purpose: Ivytown frontend/decode/uop-delivery event table for branch resteers, DSB/MITE transitions, I-cache behavior, IDQ delivery, and frontend under-delivery.
- Important symbols/configuration: major families are `BACLEARS.*`, `DSB2MITE_SWITCHES.*`, `DSB_FILL.*`, `ICACHE.*`, `IDQ.*`, and `IDQ_UOPS_NOT_DELIVERED.*`; `CounterMask`, `EdgeDetect`, and `Invert` are used heavily to turn base signals into cycle or occurrence style counters.
- Dependencies: `ivt-metrics.json` consumes these events for frontend-bound, fetch-latency, fetch-bandwidth, DSB/MITE/MS switch, icache-miss, and LCP-related diagnostics.
- Integration role: this is the frontend side of topdown analysis, providing the raw uop-supply signals that pair with backend `UOPS_*`, `RS_EVENTS.*`, and retirement counters.
- Risks: many `IDQ.*` names differ only by source path or counting mode; confusing `*_UOPS`, `*_CYCLES`, and `*_OCCUR` materially changes interpretation.
- Study notes: mentally partition the file into fetch-path selection (`DSB`, `MITE`, `MS`), fetch miss/stall causes (`ICACHE`, resteers), and delivery shortfall (`IDQ_UOPS_NOT_DELIVERED`).
