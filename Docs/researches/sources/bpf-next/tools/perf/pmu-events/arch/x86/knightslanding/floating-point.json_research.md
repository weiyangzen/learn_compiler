# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/knightslanding/floating-point.json

Source group: `group-004505-2bf54da23371`
Grouped report: `Docs/researches/groups/group-004505-2bf54da23371_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/knightslanding/floating-point.json`
- Purpose: defines a small floating-point/SIMD-focused subset of Knights Landing events.
- Important symbols/configuration: `MACHINE_CLEARS.FP_ASSIST` (`0xC3`/`0x4`) counts FP-assist clears; `UOPS_RETIRED.PACKED_SIMD` (`0xC2`/`0x40`) counts packed SIMD uops; `UOPS_RETIRED.SCALAR_SIMD` (`0xC2`/`0x20`) counts scalar SIMD uops. All target counters `0,1`.
- Dependencies: relies on the same core PMU event machinery as `pipeline.json`, especially `UOPS_RETIRED.*`.
- Integration role: offers higher-level SIMD mix indicators for perf users without requiring manual raw event programming.
- Risks: both SIMD events count micro-ops, not instructions, and the packed counter explicitly ignores vector width and mask activity. That makes them poor proxies for actual FLOP volume or 128/256/512-bit utilization.
- Study notes: `PACKED_SIMD` includes integer packed SIMD too, not just floating-point work. `FP_ASSIST` is more about exceptional/slow-path behavior than overall FP throughput.
