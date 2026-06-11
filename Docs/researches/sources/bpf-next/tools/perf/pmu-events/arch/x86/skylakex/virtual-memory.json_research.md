# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/virtual-memory.json

Source group: `group-004529-26147fa07ce9`
Grouped report: `Docs/researches/groups/group-004529-26147fa07ce9_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/virtual-memory.json`
This is the Skylake-X core PMU event catalog for TLB misses, page walks, EPT walks, and TLB flushes. It describes virtual-memory translation costs visible to `perf`.

Important symbols/configuration:
- Event families are `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, `EPT.WALK_PENDING`, `ITLB.ITLB_FLUSH`, and `TLB_FLUSH.*`.
- Several events share the same `EventCode` and distinguish meaning through `UMask`; e.g. load-page-walk events use `EventCode: 0x08`.
- `CounterMask: "1"` on `*.WALK_ACTIVE` marks a cycle-level “at least one PMH busy” condition, while `*.WALK_PENDING` counts per busy PMH per cycle.
- `SampleAfterValue` is present throughout, indicating recommended sampling thresholds for perf tooling.
- Page-size specificity is encoded in event names like `WALK_COMPLETED_4K`, `2M_4M`, `1G`.

Dependencies/integration role:
- Depends on perf’s generic core PMU event parser rather than uncore units.
- Provides the event metadata used when profiling translation overhead, TLB reach, and virtualization-related EPT activity.

Risks:
- `WALK_ACTIVE` vs `WALK_PENDING` are semantically close but materially different; confusing them breaks latency/parallelism interpretation.
- Descriptions note that EPT page-walk duration is excluded from some Skylake events, so virtualization analysis must not assume symmetry with native walks.
- The file exposes only events, not the formulas needed to derive miss cost; users must normalize externally.

Study notes:
- The clean separation of load/store/instruction TLB paths is useful for pinpointing whether translation pressure is data-side or frontend-side.
- `STLB_HIT` events are the key “not a full walk” counters and are worth pairing with `MISS_CAUSES_A_WALK`.
