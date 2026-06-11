# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/frontend.json

Source group: `group-004521-4732a0885e65`
Grouped report: `Docs/researches/groups/group-004521-4732a0885e65_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/frontend.json`
- Purpose: Sierra Forest frontend-focused event catalog covering branch resteers, tagged retired instructions with frontend-bound causes, instruction cache accesses/misses, and micro-sequencer busy time.
- Important symbols/configuration: `BACLEARS.ANY` is a direct frontend correction event; `FRONTEND_RETIRED.*` exposes cause-tagged retired instructions; `ICACHE.ACCESSES/MISSES` tracks fetch-line behavior; `MS_DECODED.MS_BUSY` measures micro-sequencer occupancy.
- Dependencies/integration role: these are core PMU events that complement `pipeline.json` topdown FE counters with more concrete cause/event views.
- Risks: `FRONTEND_RETIRED.*` events are post-tagged retired-instruction counts, not direct stall-cycle counts, so mixing them with `TOPDOWN_FE_BOUND.*` or `ICACHE.MISSES` without normalization can mislead. Descriptions also imply tagging heuristics rather than purely orthogonal categories.
- Study notes: this file is best read as “specific FE evidence” while `pipeline.json` provides the aggregate slot-based topdown FE model. `BACLEARS`, `BRANCH_DETECT`, and `BRANCH_RESTEER` terminology should be kept distinct.
