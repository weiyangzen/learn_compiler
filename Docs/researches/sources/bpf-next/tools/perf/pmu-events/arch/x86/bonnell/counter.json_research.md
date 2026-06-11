# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/bonnell/counter.json

Source group: `group-004464-1d8a932a7c04`
Grouped report: `Docs/researches/groups/group-004464-1d8a932a7c04_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/bonnell/counter.json`
- Purpose: declares Bonnell PMU counter inventory.
- Important symbols/configuration: `Unit: core`, `CountersNumFixed: 4`, `CountersNumGeneric: 2`.
- Dependencies: used by perf metadata handling rather than event selection logic.
- Integration role: informs tooling about architectural capacity limits for this PMU description set.
- Risks: this is purely capability metadata; it does not describe encodings, so it must be interpreted alongside the event JSON files.
- Study notes: useful anchor for understanding why all Bonnell event files consistently use only counters `0,1` plus fixed counters.
