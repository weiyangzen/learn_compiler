# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmont/counter.json

Source group: `group-004483-b0813b8ec096`
Grouped report: `Docs/researches/groups/group-004483-b0813b8ec096_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmont/counter.json`
- Purpose: minimal PMU topology descriptor for Goldmont core counters.
- Important symbols/configuration: `Unit: "core"`, `CountersNumFixed: "3"`, `CountersNumGeneric: "4"`.
- Dependencies: consumed by perf’s event tables/build logic to know available counter resources for this PMU.
- Integration role: this file is configuration, not event taxonomy; it anchors scheduling/availability assumptions for the rest of the Goldmont event JSON set.
- Risks: tiny but critical. Any mismatch with real hardware would affect counter multiplexing or event validation across all Goldmont aliases.
- Study notes: use it as the quick sanity check for how many fixed/generic counters Goldmont exposes before analyzing any event-placement constraints.
