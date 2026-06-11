# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/uncore-power.json

Source group: `group-004502-a842c485e8e1`
Grouped report: `Docs/researches/groups/group-004502-a842c485e8e1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/uncore-power.json`
- Purpose: captures Ivytown `PCU` uncore power-management events for package/core C-states, frequency/voltage transitions, thermal/current/power constraints, and occupancy-style power state tracking.
- Important symbols/configuration: all events use `Unit=PCU`, `PerPkg=1`, usually `Counter=0-3`. Notable families are per-core transition/delayed-abort/demotion events, `UNC_P_FREQ_*`, `UNC_P_PKG_C_STATE_RESIDENCY_*`, `UNC_P_POWER_STATE_OCCUPANCY.*` with explicit `Filter: occ_sel=...`, and voltage/prochot transition counters.
- Dependencies/integration: depends on perf supporting PCU uncore programming and extra filter strings such as `occ_sel=1/2/3`. The occupancy events are notable because the filter is not expressed through `UMask`; parsers must preserve the literal filter text.
- Integration role: provides the raw package-level power telemetry later consumed by dashboards or metrics for residency, throttling causes, and uncore frequency limiting. The separate per-core event names avoid runtime core-id filters for several behaviors.
- Risks: many entries are repetitive per core, so naming/index mistakes would be hard to spot. `UNC_P_PKG_C_EXIT_LATENCY` and `UNC_P_PKG_C_EXIT_LATENCY_SEL` share the same `EventCode`, suggesting either an alias or an incomplete selector story. Some interpretations depend on external programming state, especially frequency-band and occupancy filters.
- Study notes: group the file into four lenses: core C-state management, package C-state residency, uncore frequency limiters (`MAX_*` and `MIN_*`), and transition costs (`FREQ_TRANS`, `VOLT_TRANS`, `TOTAL_TRANSITION_CYCLES`). `UNC_P_CLOCKTICKS` is the wall-time anchor for PCU analysis.
