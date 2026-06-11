# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/counter.json

Source group: `group-004489-9d1fc6c87bd1`
Grouped report: `Docs/researches/groups/group-004489-9d1fc6c87bd1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/counter.json`
This is capability metadata, not an event list. It declares fixed and generic counter counts per PMU unit for Haswell-EP/EX: `core`, `CBOX`, `HA`, `IRP`, `PCU`, `QPI`, `R2PCIe`, `R3QPI`, `SBOX`, `UBOX`, and `iMC`.

Important symbols are `Unit`, `CountersNumFixed`, and `CountersNumGeneric`. The file states core PMU width (`3` fixed, `4` generic) and the generic counter budget for each uncore block.

Integration role is scheduling/planning metadata for `perf`: it informs multiplexing limits, event-group feasibility, and likely model descriptions. It complements raw event files by describing available hardware slots.

Risk is low, but bad values here would cascade into incorrect grouping or overcommit assumptions. Study notes: use this as the hardware resource table when assessing `NO_GROUP_EVENTS` pressure from metric formulas.
