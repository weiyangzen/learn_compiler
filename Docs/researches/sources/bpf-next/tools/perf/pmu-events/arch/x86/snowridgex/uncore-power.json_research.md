# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/uncore-power.json

Source group: `group-004531-94cfb787ba54`
Grouped report: `Docs/researches/groups/group-004531-94cfb787ba54_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/uncore-power.json`
- Purpose: Snow Ridge X PCU/uncore power-management event table, focused on package C-state residency, phase shedding, frequency clipping/limits, PROCHOT, transition time, and occupancy of core power states.
- Important symbols/config: All events use `Unit: PCU` and `PerPkg: 1`; key families are `UNC_P_PKG_RESIDENCY_*`, `UNC_P_FREQ_*`, `UNC_P_FIVR_PS_*`, `UNC_P_POWER_STATE_OCCUPANCY.*`, and thermal/power throttling indicators like `UNC_P_PROCHOT_*` and `UNC_P_PMAX_THROTTLED_CYCLES`.
- Dependencies/integration: Same PMU-events schema dependency as the other JSON files; this file complements `uncore-memory.json` by exposing package-level causes for throttling or latency shifts that can explain memory-controller behavior.
- Risks/study notes: Most entries are `Experimental`; descriptions distinguish “upper limit” vs “lower limit” constraints, which matters for interpretation. Occupancy and residency counters are not the same as transition counters, so combining them without understanding exclusion/overlap can mislead.
