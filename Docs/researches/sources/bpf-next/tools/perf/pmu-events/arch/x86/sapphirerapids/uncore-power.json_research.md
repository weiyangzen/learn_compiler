# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-power.json

Source group: `group-004521-4732a0885e65`
Grouped report: `Docs/researches/groups/group-004521-4732a0885e65_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-power.json`
- Purpose: Sapphire Rapids package-control/power-unit event catalog for the `PCU` PMU.
- Important symbols/configuration: every record uses `Unit: "PCU"` with package scope via `PerPkg: "1"`. Core fields are `EventName`, `EventCode`, and sometimes `PublicDescription`; many are flagged `Experimental`.
- Visible event families: clocking (`UNC_P_CLOCKTICKS`), frequency limits/transitions (`UNC_P_FREQ_*`, AVX clipping), phase shedding (`UNC_P_FIVR_PS_*`, `UNC_P_MEMORY_PHASE_SHEDDING_CYCLES`), package C-state residency, core C-state occupancy, throttling/PROCHOT/VR hot, and transition-cycle counters.
- Dependencies/integration role: consumed by perf as uncore package PMU metadata. The file provides the symbolic mapping needed for power-management and residency analysis on Sapphire Rapids without hardcoding encodings in perf itself.
- Risks: mostly experimental coverage, sparse masks, and one counter-constrained event (`UNC_P_PMAX_THROTTLED_CYCLES` only on `Counter: "0"`). Users/scripts must not assume all PCU events are symmetric across counters or stable across steppings.
- Study notes: this file is small and structured; the most useful mental grouping is “frequency management,” “residency/occupancy,” and “throttle/thermal.” It complements `uncore-memory.json` by giving the package-level power context for observed memory-controller behavior.
