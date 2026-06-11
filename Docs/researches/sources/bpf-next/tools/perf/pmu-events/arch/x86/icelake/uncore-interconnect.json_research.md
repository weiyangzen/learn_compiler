# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/uncore-interconnect.json

Source group: `group-004493-66af7ff00741`
Grouped report: `Docs/researches/groups/group-004493-66af7ff00741_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/uncore-interconnect.json`
- Purpose: package-level uncore interconnect/arbiter traffic counters for Ice Lake.
- Important symbols: `UNC_ARB_COH_TRK_REQUESTS.ALL` and `UNC_ARB_TRK_REQUESTS.ALL`, both on `Unit: "ARB"`, `Counter: "1"`, `PerPkg: "1"`.
- Dependencies: `icl-metrics.json` uses these for `tma_info_system_dram_bw_use`.
- Integration role: provides coarse-grained package traffic totals that complement core-local demand-load/store counters when estimating external bandwidth use.
- Risks: only one exposed counter index suggests multiplexing pressure if both are sampled together; package-scoped values must be normalized carefully before comparing with per-thread TMA fractions.
- Study notes: the coherent/non-coherent split is minimal but important; it lets higher-level metrics approximate total external traffic rather than only core demand loads.
