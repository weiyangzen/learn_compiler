# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/jaketown/memory.json

Source group: `group-004503-a6fbb08cbac4`
Grouped report: `Docs/researches/groups/group-004503-a6fbb08cbac4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/jaketown/memory.json`
- Purpose: defines Jaketown core PMU memory-related events for `perf`, covering machine clears, retired load-latency sampling, misaligned accesses, and a large set of `OFFCORE_RESPONSE.*` filters.
- Important symbols/configuration: each record is a declarative event spec keyed by `EventName`, `EventCode`, `UMask`, and `Counter`. The notable special cases are `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` with `MSRIndex: 0x3F6`, threshold-like `MSRValue`s, `PEBS: 2`, and `Counter: 3`; and `OFFCORE_RESPONSE.*` events with paired `EventCode: "0xB7, 0xBB"` plus `MSRIndex: "0x1a6,0x1a7"` and filter `MSRValue`s.
- Dependencies: depends on perf’s PMU-events JSON loader and on Jaketown PMU/uncore programming rules. `OFFCORE_RESPONSE` entries require extra MSR programming; PEBS-tagged entries depend on precise sampling support.
- Integration role: this is the memory/offcore catalog that higher-level metrics or direct `perf stat/record` users can reference by symbolic event name instead of raw encodings.
- Risks: counter constraints are easy to violate (`MEM_TRANS_RETIRED.*` is PMC3-only); `OFFCORE_RESPONSE` filters are opaque bitmasks and likely fragile if copied across µarches; mixed fixed-purpose and sampled events mean user tooling must respect PEBS/MSR requirements. The repeated `SampleAfterValue` fields look advisory, not semantic.
- Study notes: the file naturally clusters into four families: `MACHINE_CLEARS`, `MEM_TRANS_RETIRED`, `MISALIGN_MEM_REF`, and `OFFCORE_RESPONSE`. For understanding, compare how the same request class is split by source (`DEMAND_CODE_RD`, `DEMAND_DATA_RD`, `PF_L2_*`, `PF_LLC_*`) and response (`LOCAL_DRAM`, `REMOTE_DRAM`, `REMOTE_HITM`, `REMOTE_HIT_FORWARD`, `ANY_RESPONSE`).
