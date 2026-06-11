# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/uncore-power.json

Source group: `group-004469-217e0a3f2934`
Grouped report: `Docs/researches/groups/group-004469-217e0a3f2934_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/uncore-power.json`
- Purpose: PMU event definitions for the Broadwell-DE package control unit (`Unit: PCU`), exposing power-management, frequency-limiting, package C-state residency, and per-core transition/demotion telemetry to perf.
- Important symbols/configuration: the table includes a fixed-clock wall-time anchor (`UNC_P_CLOCKTICKS`), per-core transition cycles (`UNC_P_CORE*_TRANSITION_CYCLES`), per-core demotions (`UNC_P_DEMOTIONS_CORE*`), package residency counters (`UNC_P_PKG_RESIDENCY_*`), strongest upper/lower frequency limit reasons (`UNC_P_FREQ_MAX_*`, `UNC_P_FREQ_MIN_IO_P_CYCLES`), thermal/prochot/VR hot indicators, and occupancy-style events using `Filter: occ_sel=*` (`UNC_P_POWER_STATE_OCCUPANCY.*`).
- Dependencies: depends on perf’s ability to program PCU uncore events and pass filter fields such as `occ_sel`. Semantically it depends on PCU firmware/hardware algorithms that choose frequency and package/core power states.
- Integration role: this file gives perf symbolic access to package-level control-loop behavior that complements core performance counters. It bridges raw power-management encodings to human-meaningful causes like thermal cap, OS cap, power cap, or IO floor.
- Risks: the file is mostly regular, but the per-core expansion is manual and repetitive, which makes omissions or numbering mistakes easy to introduce. Occupancy events are distinguished only by `Filter`, so tooling must preserve filter text exactly rather than treating the `EventCode` alone as the identity.
- Study notes: treat `UNC_P_CLOCKTICKS` as the time base, residency events as state fractions, and the `FREQ_MAX_*` / `FREQ_MIN_*` events as reason codes for why frequency could not move where the workload might otherwise suggest. The occupancy event is the key compact encoding pattern in this file.
