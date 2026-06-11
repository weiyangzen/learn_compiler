# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/clearwaterforest/counter.json

Source group: `group-004477-dfe50da62ef8`
Grouped report: `Docs/researches/groups/group-004477-dfe50da62ef8_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/clearwaterforest/counter.json`
- Purpose: minimal PMU capability descriptor for Clearwater Forest core counters.
- Important symbols/config: `Unit: "core"`, `CountersNumFixed: "3"`, `CountersNumGeneric: "39"`.
- Dependencies/integration: consumed by perf’s PMU-events metadata layer to know how many fixed and programmable counters exist for this CPU model.
- Integration role: informs scheduling/validation of event groups and explains why later files reference fixed counters and high-numbered topdown counters.
- Risks: tiny but foundational; if these counts are wrong, event scheduling and fixed-counter alias mapping will be wrong across the whole model.
- Study notes: this file explains the fixed-counter references in `pipeline.json` and the unusually large generic-counter budget.
