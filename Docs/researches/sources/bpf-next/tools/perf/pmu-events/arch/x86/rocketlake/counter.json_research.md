# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/counter.json

Source group: `group-004514-1ae6fd86c4f9`
Grouped report: `Docs/researches/groups/group-004514-1ae6fd86c4f9_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/counter.json`
- Purpose: hardware counter-capacity manifest for Rocket Lake units.
- Important fields: `Unit`, `CountersNumFixed`, `CountersNumGeneric`. Units listed are `core`, `ARB`, and `CLOCK`.
- Configuration visible: `core` exposes 4 fixed and 8 generic counters; `ARB` exposes 2 generic counters and no fixed counters; `CLOCK` exposes 1 fixed counter only.
- Integration role: provides structural PMU-capability metadata rather than events, likely used to validate counter availability per unit.
- Risks: numeric values are inconsistently encoded as strings and integers; consumers need tolerant parsing. The unit names are terse and require matching logic elsewhere.
- Study notes: use this as a constraint file when reading Rocket Lake event tables: not every event’s advertised counter set can exceed these unit capacities.
