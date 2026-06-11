# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereex/counter.json

Source group: `group-004534-c4f6c9caadac`
Grouped report: `Docs/researches/groups/group-004534-c4f6c9caadac_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereex/counter.json`
- Purpose: minimal capability descriptor for the Westmere-EX PMU.
- Important symbols/config: `Unit: "core"`, `CountersNumFixed: "4"`, `CountersNumGeneric: "4"`.
- Dependencies/integration role: this metadata informs perf tooling how many fixed and programmable counters exist for this PMU model, which matters when validating event placement and multiplexing.
- Risks: correctness is foundational; if these counts are wrong, scheduler decisions for fixed events like `INST_RETIRED.ANY` or `CPU_CLK_UNHALTED.*` become invalid.
- Study notes: treat this as machine-description metadata that complements the event JSON files rather than an event catalog itself.
