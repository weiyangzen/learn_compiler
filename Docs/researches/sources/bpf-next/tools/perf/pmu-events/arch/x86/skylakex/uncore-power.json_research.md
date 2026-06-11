# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-power.json

Source group: `group-004529-26147fa07ce9`
Grouped report: `Docs/researches/groups/group-004529-26147fa07ce9_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-power.json`
This file defines Skylake-X `PCU` uncore power-management events. Its purpose is to expose package power/frequency limiting, package C-state residency, phase shedding, and thermal throttling through `perf`.

Important symbols/configuration:
- Every entry uses `Unit: "PCU"` and mostly `Counter: "0,1,2,3"` with `PerPkg: "1"`.
- Core timing anchor is `UNC_P_CLOCKTICKS`, described as fixed 1 GHz `pclk` wall-time style measurement.
- Frequency-control visibility includes `UNC_P_FREQ_MAX_LIMIT_THERMAL_CYCLES`, `UNC_P_FREQ_MAX_POWER_CYCLES`, `UNC_P_FREQ_MIN_IO_P_CYCLES`, and `UNC_P_FREQ_TRANS_CYCLES`.
- Package residency events are explicit: `UNC_P_PKG_RESIDENCY_C0_CYCLES`, `C2E`, `C3`, `C6`.
- Occupancy event `UNC_P_POWER_STATE_OCCUPANCY.*` reuses `EventCode: 0x80` with different `UMask` values for core C-state population.

Dependencies/integration role:
- Consumed by the perf PMU event loader for the Skylake-X `PCU` PMU.
- Supplies package-level power/thermal observability complementary to `iMC` memory-power events.

Risks:
- Almost all events are marked `Experimental`, so semantics may be less battle-tested.
- Residency and transition events are easy to misread together: descriptions explicitly say residency excludes transition time.
- The occupancy events represent counts of cores in a state, not simple boolean residency.

Study notes:
- `UNC_P_CLOCKTICKS` is the normalization baseline for most cycle-based package power analysis.
- This file is narrower than `uncore-memory.json`: mostly control-loop and residency instrumentation, not traffic accounting.
