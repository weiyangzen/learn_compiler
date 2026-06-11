# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/uncore-power.json

Source group: `group-004473-4d642af773f7`
Grouped report: `Docs/researches/groups/group-004473-4d642af773f7_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/uncore-power.json`
Purpose: Broadwell-X package control unit (`PCU`) PMU event table for package/core power-state residency, C-state transitions/demotions, thermal/power frequency limits, frequency transition time, and related power-management signals.

Important symbols/configuration: records use `Unit: "PCU"` and `PerPkg: "1"`. Key families are:
`UNC_P_CORE*_TRANSITION_CYCLES` and `UNC_P_DEMOTIONS_CORE*` for per-core C-state behavior,
`UNC_P_PKG_RESIDENCY_C*` for package residency,
`UNC_P_FREQ_MAX_*`, `UNC_P_FREQ_MIN_IO_P_CYCLES`, `UNC_P_FREQ_TRANS_CYCLES` for frequency control limits and transitions,
`UNC_P_POWER_STATE_OCCUPANCY.*` with explicit `Filter: "occ_sel=..."` for occupancy-style core-state counting,
`UNC_P_PROCHOT_*`, `UNC_P_VR_HOT_CYCLES`, `UNC_P_MEMORY_PHASE_SHEDDING_CYCLES` for throttling/thermal signals,
`UNC_P_CLOCKTICKS` as the fixed-rate wall-time-like baseline.

Dependencies/integration role: this JSON supplies perf with raw PCU event definitions and required filter strings. It bridges package-level firmware/power-management state into the perf event namespace, complementing core PMU and uncore functional units like memory or I/O.

Risks: occupancy events are filter-sensitive; `EventCode 0x80` is reused with different `occ_sel` values, so losing the `Filter` changes semantics completely. Per-core event expansion is repetitive and prone to transcription errors. These metrics are also easy to misinterpret as direct performance counters when many are policy/state indicators rather than workload counters.

Study notes: use `UNC_P_CLOCKTICKS` to normalize residency and throttle durations. Separate three layers mentally: residency (`PKG_RESIDENCY_*`), transition overhead (`*_TRANSITION_CYCLES`), and limiting factors (`FREQ_MAX_*`, `PROCHOT`, `VR_HOT`). The occupancy events are especially useful because they summarize “how many cores were in a state” rather than just “whether the package was in a state.”
