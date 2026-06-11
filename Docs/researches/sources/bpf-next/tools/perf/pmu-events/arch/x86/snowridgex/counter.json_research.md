# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/counter.json

Source group: `group-004529-26147fa07ce9`
Grouped report: `Docs/researches/groups/group-004529-26147fa07ce9_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/counter.json`
This file is a compact hardware-topology descriptor for Snow Ridge PMU counter availability by unit. It does not define events; it defines how many fixed and generic counters each PMU block exposes.

Important symbols/configuration:
- Units listed: `core`, `CHA`, `IIO`, `IRP`, `iMC`, `M2M`, `M2PCIe`, `PCU`, `UBOX`.
- `core` exposes `3` fixed and `4` generic counters.
- `iMC` exposes `1` fixed and `4` generic counters.
- Most uncore blocks expose `4` generic counters; `IRP` and `UBOX` are smaller.

Dependencies/integration role:
- Serves as capability metadata for perf PMU event scheduling/validation on Snow Ridge.
- Complements per-event JSON files by telling tooling how many concurrent counters each unit can actually host.

Risks:
- There is a typing inconsistency: `UBOX` uses numeric `CountersNumFixed: 1` while most other values are strings. A tolerant parser is likely assumed.
- If this file drifts from real hardware or driver exposure, perf may oversubscribe or unnecessarily reject event groupings.

Study notes:
- This file is the quick reference for “can these events be grouped?” questions.
- The presence of separate entries for many uncore units shows the event files should be read alongside PMU namespace/unit selection, not as globally interchangeable counters.
