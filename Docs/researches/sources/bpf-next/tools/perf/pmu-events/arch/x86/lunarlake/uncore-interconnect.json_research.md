# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/uncore-interconnect.json

Source group: `group-004508-ee2e4bdab43b`
Grouped report: `Docs/researches/groups/group-004508-ee2e4bdab43b_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/uncore-interconnect.json`
- Purpose: minimal Lunarlake uncore interconnect PMU definition.
- Important symbols/config: single `SANTA` event `UNC_CLOCK.SOCKET`, fixed counter (`Counter: "FIXED"`), package-scoped (`PerPkg: "1"`), `EventCode: 0xff`.
- Dependencies/integration: requires the `SANTA` uncore PMU block; likely serves as a base clock/reference for interconnect-level measurements.
- Risks: only one event is exposed here, so tooling that expects richer interconnect coverage must look elsewhere; package scope means it is not comparable to per-core counters without normalization.
- Study notes: treat this as a socket/UCLK timebase, not a workload classification signal.
