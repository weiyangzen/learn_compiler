# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/uncore-memory.json

Source group: `group-004458-c0c3f9c18b97`
Grouped report: `Docs/researches/groups/group-004458-c0c3f9c18b97_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/uncore-memory.json`
- Purpose: package-level memory-controller PMU catalog for DRAM traffic, page behavior, ACT/CAS/PRE commands, VC traffic, and free-running MC0/MC1 read/write counters.
- Important symbols/configuration: two styles coexist. Free-running counters use units `imc_free_running_0` and `imc_free_running_1` with fixed `EventCode: 0xff`; programmable iMC events use unit `iMC` with command/page/request names like `UNC_M_CAS_COUNT_RD`, `UNC_M_DRAM_PAGE_HIT_RD`, `UNC_M_PRE_COUNT_PAGE_MISS`, `UNC_M_VC0_REQUESTS_RD`. All entries are `PerPkg: 1`.
- Dependencies: depends on uncore memory-controller PMUs and on correct unit selection per controller style. Free-running counters are controller-specific (`MC0`, `MC1`), while `iMC` entries look more generic across controller instances/counters.
- Integration role: this file is the DRAM-facing layer for bandwidth and row-buffer behavior, complementing core-side latency/miss counters with actual controller activity.
- Risks: free-running counters and programmable counters may expose related but not identical views of traffic; readers must not assume interchangeability. Event names imply “sum of all channels” for MC0/MC1 freerun counters, so channel granularity is absent here. Some descriptions are terse and require understanding DRAM command semantics.
- Study notes: separate the file into bandwidth counters (`RDCAS/WRCAS`), command counters (`ACT/CAS/PRE`), row-buffer locality (`PAGE_HIT/EMPTY/MISS`), thermal state, and VC/prefetch request sources. This is the best file here for deriving read/write bandwidth and page-hit efficiency.
