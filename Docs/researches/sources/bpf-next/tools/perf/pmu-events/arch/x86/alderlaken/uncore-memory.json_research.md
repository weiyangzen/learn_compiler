# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlaken/uncore-memory.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlaken/uncore-memory.json`
Provides package-scope memory-controller events, including free-running MC0/MC1 CAS counters and general iMC command/page-status telemetry. Important symbols are `UNC_MC{0,1}_{RDCAS,WRCAS}_COUNT_FREERUN` with `Unit` `imc_free_running_*`, plus `UNC_M_*` events for ACT/CAS/PRE, page hit/miss/empty, thermal state, prefetch, VC0/VC1 traffic, and clock ticks under `Unit: "iMC"`. It integrates with perf’s uncore PMU support for DRAM bandwidth and controller behavior studies. Risks: counters are per package and unit-specific, `Counter` numbers are sparse and unit-dependent, and free-running vs programmable iMC semantics should not be conflated. Study notes: this file is the low-level basis for DRAM bandwidth accounting, with 64B granularity spelled out in descriptions.
