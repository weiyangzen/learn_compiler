# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/counter.json

Source group: `group-004516-945d6b1e72ab`
Grouped report: `Docs/researches/groups/group-004516-945d6b1e72ab_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/counter.json`
- Purpose: declares counter inventory per PMU unit for Sandy Bridge.
- Important symbols/config: `core` has `3` fixed and `4` generic counters; uncore `ARB` has `1` fixed and `2` generic; `CBOX` has `2` generic and no fixed counters.
- Dependencies/integration: unit names match event files that declare `Unit` such as `ARB` and `CBOX`; perf can use this to validate scheduling and multiplexing expectations.
- Risks/study notes: if unit names drift from uncore event files or hardware reality, perf scheduling errors become hard to diagnose. Treat this as the capacity model for the surrounding JSON catalogs.
