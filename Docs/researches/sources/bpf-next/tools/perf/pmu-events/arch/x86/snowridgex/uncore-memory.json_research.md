# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/uncore-memory.json

Source group: `group-004531-94cfb787ba54`
Grouped report: `Docs/researches/groups/group-004531-94cfb787ba54_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/uncore-memory.json`
- Purpose: Snow Ridge X uncore integrated-memory-controller event table; models DRAM traffic, command issuance, queueing, throttling, refresh/power states, and free-running clock sources.
- Important symbols/config: `Unit` splits normal channel PMU use (`iMC`) from freerun (`imc_free_running`); `PerPkg: 1` marks package-scoped accounting; common encodings are `UNC_M_CAS_COUNT.*`, `UNC_M_PRE_COUNT.*`, `UNC_M_RPQ_*`, `UNC_M_WPQ_*`, power/throttle events, and derived aliases `LLC_MISSES.MEM_READ` / `.MEM_WRITE` with `ScaleUnit: 64Bytes`. `MetricExpr` appears on power percentage-style metrics.
- Dependencies/integration: Depends on the perf PMU-events JSON schema fields (`EventCode`, `UMask`, `Counter`, `MetricExpr`, `Experimental`) and on matching hardware units/counters exposed for Snow Ridge iMC channels; queue families are internally paired (`INSERTS`, `CYCLES_NE`, `OCCUPANCY`) for average-latency/occupancy derivation.
- Risks/study notes: Many entries are `Experimental`; several descriptions note non-additive behavior when multiple ranks are selected, so naive aggregation can be wrong. Page-policy interpretation matters (`RD_REG`, `RD_PRE_*`, underfill variants). Good file to study for uncore naming conventions, channel/package scoping, and how perf encodes derived bandwidth-like aliases from raw CAS counters.
