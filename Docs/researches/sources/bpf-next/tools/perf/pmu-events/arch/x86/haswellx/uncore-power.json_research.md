# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/uncore-power.json

Source group: `group-004492-c1d94bd4eda4`
Grouped report: `Docs/researches/groups/group-004492-c1d94bd4eda4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/uncore-power.json`
- Purpose: HaswellX `PCU` uncore power-management PMU table for package/core C-state behavior, uncore frequency constraints, throttling, and residency accounting.
- Important symbols/config: `Unit="PCU"` and `PerPkg=1` throughout. Key families are `UNC_P_CLOCKTICKS`, per-core `*_TRANSITION_CYCLES`, per-core `DEMOTIONS`, frequency band/residency and min/max limit events, package C-state residencies, occupancy events using `Filter: occ_sel=*`, and thermal/PROCHOT/VR-hot indicators.
- Dependencies/integration: package-scoped power telemetry definitions for perf’s PMU-events layer; relies on filter support for occupancy events and per-core event naming baked into the PCU PMU.
- Risks: some naming/documentation appears inconsistent. `UNC_P_UFS_TRANSITIONS_NO_CHANGE` and `UNC_P_UFS_TRANSITIONS_RING_GV` share the same event code and same description text, which suggests ambiguity or duplication. Per-core tables are manual enumerations, so omissions or numbering mistakes are easy to introduce. Occupancy events depend on extra filter syntax rather than just `UMask`.
- Study notes: the file is best understood in three clusters: time base (`CLOCKTICKS`), residency/transition accounting (`PKG_RESIDENCY_*`, `*_TRANSITION_CYCLES`, demotions), and frequency/power limits (`FREQ_*`, `PROCHOT`, `VR_HOT`). `occ_sel` is a notable schema feature here because it encodes state choice outside `UMask`.
