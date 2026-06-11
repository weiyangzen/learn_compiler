# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-power.json

Source group: `group-004477-dfe50da62ef8`
Grouped report: `Docs/researches/groups/group-004477-dfe50da62ef8_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-power.json`
- Purpose: Cascade Lake X PCU/power-controller uncore event definitions for package residency, throttling, phase shedding, and frequency-limit diagnostics.
- Important symbols/config: all entries use `Unit: "PCU"` and `PerPkg: "1"`. Most are `Experimental`. Events cover pclk wall-time (`UNC_P_CLOCKTICKS`), package C-state residency (`UNC_P_PKG_RESIDENCY_*`), frequency limit causes (`UNC_P_FREQ_*`), PROCHOT/VR hot conditions, and occupancy-style core power-state tracking (`UNC_P_POWER_STATE_OCCUPANCY.*` with `UMask` filters).
- Dependencies/integration: depends on the uncore PCU PMU programming path in `perf`; `UNC_P_CLOCKTICKS` is the key normalizer for time-based analysis, similar to iMC clockticks in the memory file.
- Integration role: provides package-level power/thermal observability to correlate CPU frequency behavior and residency with other core or uncore PMU data.
- Risks: documentation depth is uneven; several events are name-only with little semantic detail. Because almost everything is `Experimental`, users and tooling must treat stability and portability cautiously. Occupancy semantics rely on consumers understanding that counts can represent “number of cores in state,” not simple event occurrences.
- Study notes: good anchors are `UNC_P_CLOCKTICKS`, package C-state residency events, strongest upper/lower frequency limit events, and `UNC_P_TOTAL_TRANSITION_CYCLES`; the rest elaborate specific thermal or regulator paths.
