# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/uncore-interconnect.json

Source group: `group-004515-fda8596730cb`
Grouped report: `Docs/researches/groups/group-004515-fda8596730cb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/uncore-interconnect.json`
Purpose: package-scoped uncore arbitration/interconnect event table for Rocket Lake, focused on ARB tracker requests and occupancy.

Important symbols/configuration:
- Request counters: `UNC_ARB_TRK_REQUESTS.ALL`, `UNC_ARB_TRK_REQUESTS.RD`, `UNC_ARB_COH_TRK_REQUESTS.ALL`.
- Occupancy counters: `UNC_ARB_TRK_OCCUPANCY.ALL`, `UNC_ARB_TRK_OCCUPANCY.RD`, `UNC_ARB_REQ_TRK_OCCUPANCY.DRD`, `UNC_ARB_DAT_OCCUPANCY.ALL`, `UNC_ARB_DAT_OCCUPANCY.RD`.
- All entries are `PerPkg: 1` and `Unit: "ARB"`, so they are uncore/package rather than per-core PMU events.
- Several entries are flagged `Experimental: 1`, indicating weaker stability/validation expectations.

Dependencies/integration role:
- `rkl-metrics.json` uses these events for DRAM bandwidth, memory parallelism, and external-memory latency estimates such as `tma_info_system_dram_bw_use`, `tma_info_system_mem_parallel_reads`, and `tma_info_system_mem_read_latency`.
- These events extend core PMU analysis with package-level traffic/occupancy visibility.

Risks:
- Counter availability is narrow (`Counter 0` or `1` only), so simultaneous uncore measurements are constrained.
- Occupancy-style events are cycle-accumulated quantities, not simple request counts; ratios must pair numerator/denominator carefully.
- `Experimental` flags suggest consumers should expect model-specific quirks or weaker guarantees than architectural core events.

Study notes:
- `REQUESTS.*` and `OCCUPANCY.*` are complementary: one approximates volume, the other time-in-flight.
- The `RD` subset matters because several latency/bandwidth metrics explicitly isolate read traffic.
