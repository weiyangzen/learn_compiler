# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/uncore-memory.json

Source group: `group-004502-a842c485e8e1`
Grouped report: `Docs/researches/groups/group-004502-a842c485e8e1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/uncore-memory.json`
- Purpose: defines Ivytown integrated memory controller (`iMC`) uncore events covering DRAM command mix, queue occupancy, major modes, power/throttle states, rank/bank-level accesses, and write/read pipeline behavior.
- Important symbols/configuration: common schema fields are `EventCode`, `UMask`, `Counter=0,1,2,3`, `PerPkg=1`, `Unit=iMC`. Major event families are `UNC_M_ACT_COUNT`, `UNC_M_CAS_COUNT`, `UNC_M_PRE_COUNT`, `UNC_M_MAJOR_MODES`, `UNC_M_POWER_*`, `UNC_M_RPQ_*`, `UNC_M_WPQ_*`, and the dense `RD_CAS_RANKx.BANKy` / `WR_CAS_RANKx.BANKy` matrices.
- Dependencies/integration: relies on perf’s uncore PMU support for the `iMC` unit and on event consumers understanding that many formulas require pairing counters, e.g. occupancy plus not-empty or inserts to derive average queue occupancy/latency. Rank/bank filters are encoded as distinct symbolic events instead of free-form filters.
- Integration role: this is the low-level source for memory-bandwidth, latency, throttling, and topology-aware studies. It also feeds higher-level metrics elsewhere through names like `UNC_M_CAS_COUNT.RD/WR`.
- Risks: the table mixes cycle counters, event counters, occupancy accumulators, and state residency counters under similar naming. Some descriptions are duplicated or slightly inconsistent, e.g. `UNC_M_ACT_COUNT.BYP` says “Activate due to Write”, and the `WMM_TO_RMM.*` descriptions look copy/pasted. Consumers must trust encodings more than prose when descriptions conflict.
- Risks: the rank/bank explosion is ABI-relevant because each symbolic name hardcodes bank selection in `UMask`; tools that auto-generate menus must handle hundreds of near-duplicate entries without collapsing distinct events.
- Study notes: the most useful conceptual split is command traffic (`ACT/CAS/PRE/REFRESH`), controller scheduling state (`READ/WRITE/PARTIAL/ISOCH` modes), queues (`RPQ/WPQ`), power management (`CKE`, `DLLOFF`, `PPD`, throttling), and physical locality (`RANKx.BANKy`).
