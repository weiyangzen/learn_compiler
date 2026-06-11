# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/frontend.json

Source group: `group-004467-c3a997a3cd64`
Grouped report: `Docs/researches/groups/group-004467-c3a997a3cd64_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/frontend.json`
- Purpose: defines frontend pipeline events for branch resteers, icache misses, DSB/MITE/MS delivery, and uop under-delivery into RAT.
- Important fields: standard selector fields plus `CounterMask`, `EdgeDetect`, and `Invert` for cycle-threshold and edge-based variants.
- Key symbols/configuration: `BACLEARS.ANY`, `DSB2MITE_SWITCHES.PENALTY_CYCLES`, `ICACHE.*`, `IDQ.ALL_*`, `IDQ.MS_*`, and `IDQ_UOPS_NOT_DELIVERED.*` directly support TMA frontend-bound, fetch-latency, fetch-bandwidth, DSB/MITE, and microcode-switch metrics.
- Dependencies: feeds many formulas in `bdwde-metrics.json`, especially `tma_fetch_latency`, `tma_fetch_bandwidth`, `tma_dsb`, `tma_mite`, `tma_ms_switches`, and `tma_frontend_bound`.
- Integration role: provides the low-level event vocabulary for diagnosing instruction delivery, decode source selection, and frontend starvation.
- Risks: similar-looking IDQ events differ by source path, threshold, and cycle-vs-uop semantics; `Invert` and `CounterMask` make correct programming essential; DSB/MITE switch penalties are heuristic and may overlap with sibling causes.
