# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-power.json

Source group: `group-004483-b0813b8ec096`
Grouped report: `Docs/researches/groups/group-004483-b0813b8ec096_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-power.json`
- Purpose: Emerald Rapids PCU/uncore power-management event catalog for `perf`, focused on package power state residency, frequency limits/transitions, throttling, voltage regulator heat, and power delivery phase shedding.
- Important symbols/configuration: all events use `Unit: "PCU"` and `PerPkg: "1"`, with `Counter` mostly `0,1,2,3` except `UNC_P_PMAX_THROTTLED_CYCLES` fixed to counter `0`. Core families are `UNC_P_PKG_RESIDENCY_*`, `UNC_P_POWER_STATE_OCCUPANCY_CORES_*`, `UNC_P_FREQ_*`, `UNC_P_PROCHOT_*`, `UNC_P_FIVR_PS_*`, and `UNC_P_*TRANSITION*`.
- Dependencies: depends on a PCU PMU being exposed by the platform/kernel and on perf honoring package-scoped uncore events from the JSON schema.
- Integration role: complements the uncore memory tables by giving power/thermal context for observed memory or execution behavior, especially throttling, package C-state residency, and frequency clipping.
- Risks: many entries are marked `Experimental`, so user-facing stability may vary. The file mixes residency counters, occupancy counters, and “cycles limited by X” counters that look similar but have different semantics; consumers can misinterpret occupancy as simple event counts.
- Study notes: treat it as three groups: residency/occupancy (`PKG_RESIDENCY`, `POWER_STATE_OCCUPANCY`), frequency limiting/transition causes (`FREQ_*`, `PROCHOT`, `VR_HOT`), and regulator/power-delivery behavior (`FIVR_PS_*`, memory phase shedding).
