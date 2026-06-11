# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/uncore-interconnect.json

Source group: `group-004516-945d6b1e72ab`
Grouped report: `Docs/researches/groups/group-004516-945d6b1e72ab_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/uncore-interconnect.json`
- Purpose: Sandy Bridge uncore arbiter/interconnect event catalog for tracker occupancy, request counts, writes/evictions, coherency traffic, and socket clocking.
- Important symbols/config: all events use `Unit: "ARB"` and `PerPkg: "1"`; `UNC_ARB_TRK_OCCUPANCY.*` exposes outstanding-request pressure, `UNC_ARB_TRK_REQUESTS.*` and `UNC_ARB_COH_TRK_REQUESTS.ALL` count traffic classes, and `UNC_CLOCK.SOCKET` is the package fixed clock source.
- Dependencies/integration: paired with `counter.json`’s `ARB` inventory and referenced by system-level metrics in `snb-metrics.json`, especially socket clocks and DRAM bandwidth utilization.
- Risks/study notes: occupancy events are weighted or thresholded, not simple request totals, so they should not be compared directly with request counters. Package scope means values aggregate more than a single core’s behavior.
