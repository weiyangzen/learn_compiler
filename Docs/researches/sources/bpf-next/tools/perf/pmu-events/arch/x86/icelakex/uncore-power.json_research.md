# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-power.json

Source group: `group-004497-e324b01994a1`
Grouped report: `Docs/researches/groups/group-004497-e324b01994a1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-power.json`
- Purpose: Ice Lake Xeon PCU/uncore power-state event catalog focused on package residency, frequency clipping/limits, transition time, thermals, and phase shedding.
- Important symbols/config: all events use `Unit: "PCU"` with `PerPkg: "1"`, making them package-scoped rather than per-core. `UNC_P_CLOCKTICKS` is the baseline time source; residency and limit counters build on that.
- Dependencies: many events are interpretive only when paired with wall-clock or residency denominators, e.g. `UNC_P_FREQ_TRANS_CYCLES`, `UNC_P_FREQ_MAX_*`, `UNC_P_POWER_STATE_OCCUPANCY.*`, and package C-state residency counters.
- Integration role: complements core PMU events with socket/package power-management state, especially useful for perf metric derivation around throttling, C-state behavior, and uncore power-saving features.
- Risks: nearly every non-clock event is marked `Experimental`, so event stability and naming may be less mature. Several counters describe occupancy or residency rather than transitions, so misuse as raw counts would produce misleading conclusions.
- Study notes: anchor analysis on `UNC_P_CLOCKTICKS`, then compare residency, clipping, and transition counters against it. The `UNC_P_POWER_STATE_OCCUPANCY.CORES_*` family is especially important for relating package behavior to active-core population.
