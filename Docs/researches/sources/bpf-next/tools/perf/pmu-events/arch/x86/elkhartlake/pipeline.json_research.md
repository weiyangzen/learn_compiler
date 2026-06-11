# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/pipeline.json

Source group: `group-004478-6ffb7901ecdc`
Grouped report: `Docs/researches/groups/group-004478-6ffb7901ecdc_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/pipeline.json`
- Purpose: execution-pipeline and topdown analysis event catalog for Elkhart Lake, including retired branches, clocks, uops, machine clears, load blocks, and FE/BE/bad-speculation/retiring slot metrics.
- Important symbols/configuration: fixed-counter aliases are explicit (`INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.CORE`, `CPU_CLK_UNHALTED.REF_TSC`), while programmable aliases (`*_P`) are also present. Topdown families are `TOPDOWN_BAD_SPECULATION.*`, `TOPDOWN_BE_BOUND.*`, `TOPDOWN_FE_BOUND.*`, and `TOPDOWN_RETIRING.ALL`.
- Dependencies/integration: this is the backbone for `ehl-metrics.json` because metrics reference `INST_RETIRED.ANY`, branch retired/mispredict events, and clocks. It also complements lower-level frontend/cache files by turning symptoms into slot-accounting views.
- Risks: aliases between fixed and programmable versions must be preserved correctly. Deprecated names such as `TOPDOWN_BAD_SPECULATION.MONUKE` and `TOPDOWN_BE_BOUND.STORE_BUFFER` should not be used for new work. Topdown events count slots, not instructions or cycles directly.
- Study notes: this file is the best place to understand how Elkhart Lake exposes Intel topdown methodology in raw event form. It also shows the architectural distinction between retired-event PEBS sampling and slot-based occupancy counters.
