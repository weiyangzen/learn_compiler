# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/counter.json

Source group: `group-004513-f1a39d0869e1`
Grouped report: `Docs/researches/groups/group-004513-f1a39d0869e1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/counter.json`
Purpose: declares counter inventory per Panther Lake PMU unit.

Important symbols/configuration: three unit records are present: `cpu_atom` with `CountersNumFixed=7` and `CountersNumGeneric=8`, `cpu_core` with `4` fixed and `10` generic, and `iMC` with `0` fixed and `5` generic.

Dependencies: other Panther Lake event JSON files implicitly rely on these capacities when naming legal `Counter` slots and when perf schedules events.

Integration role: this is capability metadata rather than event data. It gives perf enough topology information to validate or schedule fixed/generic counter use per unit.

Risks: the file is small but high-impact; if unit capacities drift from hardware reality, event scheduling or validation will be wrong across the whole Panther Lake event set. `iMC` appears here even though the provided subset has no corresponding integrated-memory-controller event catalog, so this file is broader than the visible event subset.

Study notes: treat this as the normalization anchor for `Unit` and `Counter` fields elsewhere. It is especially relevant because the other files mix `cpu_atom` and `cpu_core` events with different counter ranges.
