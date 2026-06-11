# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/counter.json

Source group: `group-004485-f9b06812c13c`
Grouped report: `Docs/researches/groups/group-004485-f9b06812c13c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/counter.json`
- Purpose: Granite Rapids PMU inventory file describing generic/fixed counter counts per PMU unit.
- Important symbols/config: Each object maps `Unit` to `CountersNumFixed` and `CountersNumGeneric`. Core declares `4` fixed and `8` generic counters; most uncore units expose `4` generic; `UBOX` exposes `2`; `CXLCM` exposes `8`.
- Dependencies/integration: This file is the structural companion to the event JSONs; schedulers and tooling can use it to determine whether an event set is placeable on a PMU.
- Risks/study notes: Numeric values are inconsistently encoded as strings and bare numbers, which is a schema-hygiene risk if consumers are strict about types. It also lists units not present in the provided Granite Rapids event files (`CXLCM`, `CXLDP`, `B2HOT`, `B2UPI`, `B2CXL`, `MDF`), so this subset is incomplete by design.
