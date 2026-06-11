# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/virtual-memory.json

Source group: `group-004488-e2e8bdb0b80a`
Grouped report: `Docs/researches/groups/group-004488-e2e8bdb0b80a_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/virtual-memory.json`
- Purpose: core PMU event definitions for TLB and page-walk behavior on Granite Rapids, split into data-load, data-store, and instruction-fetch paths.
- Important schema/symbols: three families share the same structure: `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, and `ITLB_MISSES.*`; fields include `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and sometimes `CounterMask`.
- Notable content groups: `STLB_HIT`, `WALK_COMPLETED` by page size, `WALK_ACTIVE`, and `WALK_PENDING`.
- Dependencies/integration role: these records feed perf’s architectural/core event tables so TLB-walk analysis can use stable symbolic names rather than raw event encodings.
- Risks: `WALK_ACTIVE` and `WALK_PENDING` reuse the same event code and `UMask`, differing by `CounterMask`; that means one measures “cycles with at least one walk” while the other measures occupancy-like outstanding walks, and confusing them will skew latency analysis.
- Study notes: page-size breakdown is explicit for completed walks; only instruction-walk events shown here omit a 1G-specific variant; `SampleAfterValue` suggests intended default sampling periods but is not part of the hardware encoding.
