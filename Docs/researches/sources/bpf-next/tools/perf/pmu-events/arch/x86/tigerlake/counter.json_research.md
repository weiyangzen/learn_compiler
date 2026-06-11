# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/counter.json

Source group: `group-004531-94cfb787ba54`
Grouped report: `Docs/researches/groups/group-004531-94cfb787ba54_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/counter.json`
- Purpose: Declares Tiger Lake counter inventory per PMU unit rather than performance events.
- Important symbols/config: `core` exposes `CountersNumFixed: 4` and `CountersNumGeneric: 8`; `ARB` exposes two generic counters; `CLOCK` exposes one fixed counter and no generic counters.
- Dependencies/integration: This file is schema/config input for event scheduling and feasibility checks; it constrains how many simultaneous events the perf tooling can place on each PMU unit.
- Risks/study notes: Numeric fields mix quoted strings and one bare integer (`CLOCK` fixed counter), so consumers must tolerate inconsistent JSON typing. This file is small but ABI-relevant because wrong counter inventory breaks scheduling assumptions for all Tiger Lake event tables.
