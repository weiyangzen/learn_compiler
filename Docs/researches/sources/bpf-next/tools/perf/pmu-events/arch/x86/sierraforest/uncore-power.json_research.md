# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/uncore-power.json

Source group: `group-004523-5e433b72b87d`
Grouped report: `Docs/researches/groups/group-004523-5e433b72b87d_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/uncore-power.json`
- Purpose: Sierra Forest package control unit (`Unit: "PCU"`) event list for package-level clocking, throttling, residency, and power-state occupancy.
- Important symbols/configuration: `UNC_P_CLOCKTICKS` is the wall-time baseline; `UNC_P_FREQ_MAX_LIMIT_THERMAL_CYCLES`, `UNC_P_FREQ_MAX_POWER_CYCLES`, and `UNC_P_FREQ_TRANS_CYCLES` cover frequency limiting/transition overhead; package C-state residency is exposed for `C2E` and `C6`; occupancy events track number of cores in `C0/C3/C6`; `PROCHOT` events separate external vs internal throttling sources.
- Dependencies: depends on perf’s PCU uncore PMU handling and on `PerPkg` semantics, since all events are package-scoped rather than per-core.
- Integration role: complements core PMU metrics with package power-management state, letting tools correlate throughput drops with thermal/power caps or idle-state residency.
- Risks: sparse coverage compared with other uncore files means missing states/features may exist elsewhere; many entries are `Experimental`, so downstream metric formulas should avoid assuming long-term ABI stability.
- Study notes: `CLOCKTICKS` is the denominator event here; occupancy events count “number of cores in state” over time rather than state transitions, while residency events count package cycles in that state.
