# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/jaketown/uncore-power.json

Source group: `group-004504-95cf1ac0c5a5`
Grouped report: `Docs/researches/groups/group-004504-95cf1ac0c5a5_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/jaketown/uncore-power.json`
- Purpose: `PCU` power-control-unit event catalog for uncore frequency/voltage management, core C-state transitions, power-state occupancy, throttling, and thermal/PROCHOT conditions.
- Important symbols/configuration: `UNC_P_CLOCKTICKS` provides a fixed 800 MHz time base. The file groups into per-core transition/demotion events (`CORE{0..7}_TRANSITION_CYCLES`, `DEMOTIONS_CORE{0..7}`), frequency governors (`FREQ_BAND*`, `FREQ_MAX_*`, `FREQ_MIN_*`, `FREQ_TRANS_CYCLES`), state occupancy (`UNC_P_POWER_STATE_OCCUPANCY.*` with `Filter: "occ_sel=..."`), voltage transitions, and external/internal throttling (`PROCHOT`, `VR_HOT`, memory phase shedding).
- Dependencies: depends on perf honoring both the JSON fields and the extra filter string on occupancy events. Several events are only meaningful if the caller also programs thresholds or uses edge/invert modes as described in prose.
- Integration role: this is the control-plane counterpart to memory/interconnect telemetry. It explains why throughput/latency may shift even if queues are unchanged, by exposing frequency caps, voltage changes, power-state residency, and C-state churn.
- Risks: raw `EventCode` alone is insufficient for some families. `UNC_P_POWER_STATE_OCCUPANCY.*` shares `EventCode: 0x80` and is differentiated by `Filter`, while `FREQ_BAND*` events are configurable bands whose meaning depends on filter programming not shown here. A user reading only `EventName` without the filter model could misinterpret the metrics.
- Study notes: use `CLOCKTICKS` as the normalization base, then correlate `FREQ_MAX_*` and `FREQ_MIN_*` with `FREQ_TRANS_CYCLES` and occupancy events. The split between upper-limit (`MAX_*`) and lower-limit (`MIN_*`) reasons is important: one explains why frequency cannot rise, the other why it cannot fall.
