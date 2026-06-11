# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/pipeline.json

Source group: `group-004521-4732a0885e65`
Grouped report: `Docs/researches/groups/group-004521-4732a0885e65_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/pipeline.json`
- Purpose: Sierra Forest execution/pipeline event catalog, spanning retired branch classes, mispredictions, clocks and fixed-counter aliases, load-block reasons, machine clears, miscellaneous retired instructions, topdown slot-accounting events, and general uop issue/retire counts.
- Important symbols/configuration: notable schema features include fixed-counter names (`INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.*`), `Errata` tags on several branch events, many deprecated aliases, and large topdown families (`TOPDOWN_BAD_SPECULATION.*`, `TOPDOWN_BE_BOUND.*`, `TOPDOWN_FE_BOUND.*`, `TOPDOWN_RETIRING.*`).
- Dependencies/integration role: this is the main Sierra Forest core pipeline/topdown definition file. It provides both primitive counters and user-facing aliases needed by perf’s architectural and topdown analyses.
- Risks: several branch events carry errata (`SRF6`, `SRF7`), so consumers should not treat them as universally reliable. Alias pairs (`ALL`/`ALL_P`, `CORE`/`THREAD`, deprecated names) and mixed fixed-vs-programmable definitions add ambiguity if tooling deduplicates poorly. Topdown events are slot-based aggregates, not direct instruction/cycle counts.
- Study notes: read in layers: branch behavior, clocks/instructions, dependency hazards (`LD_BLOCKS`, `MACHINE_CLEARS`), misc retired ops, then topdown slot accounting, then generic uop counts. This file is the backbone for Sierra Forest topdown analysis, while thematic files add specialized evidence for each category.
