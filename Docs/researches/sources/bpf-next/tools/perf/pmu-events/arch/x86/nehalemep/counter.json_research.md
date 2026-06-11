# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemep/counter.json

Source group: `group-004511-8a197fe4d08f`
Grouped report: `Docs/researches/groups/group-004511-8a197fe4d08f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemep/counter.json`
Purpose: compact Nehalem-EP PMU capability declaration.

Important symbols/configuration: `Unit: "core"`, `CountersNumFixed: "4"`, `CountersNumGeneric: "4"`.

Dependencies/integration role: this metadata constrains scheduling of the Nehalem-EP events defined in sibling JSON files, especially fixed-counter aliases and limited-counter offcore/PEBS events.

Risks: tools must reconcile this generic/fixed count with per-event counter restrictions elsewhere; availability is not uniform just because four generic counters exist.

Study notes: use this file as a hardware-capacity baseline before interpreting event tables.
