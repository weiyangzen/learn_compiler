# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/virtual-memory.json

Source group: `group-004532-0a21c2eb16fb`
Grouped report: `Docs/researches/groups/group-004532-0a21c2eb16fb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/virtual-memory.json`

- Purpose: Tiger Lake virtual-memory/TLB event catalog for demand-load, demand-store, and instruction-fetch translation misses, page walks, and TLB flushes.
- Important symbols/configuration:
  - Families: `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, and `TLB_FLUSH.*`.
  - Page-size breakdown is explicit via `*_WALK_COMPLETED_4K`, `*_2M_4M`, and for load/store also `*_1G`.
  - `CounterMask: "1"` on `*_WALK_ACTIVE` turns occupancy into “cycles with at least one walk”; corresponding `*_WALK_PENDING` omits `CounterMask`, so it counts outstanding walks each cycle.
  - `SampleAfterValue` is consistently present, implying intended sampling defaults for perf.
- Dependencies/integration:
  - Tiger Lake metrics consume these names directly for TLB-latency, page-walk, and big-footprint analyses in `tgl-metrics.json`.
  - All entries are core PMU events with conventional `Counter` slots `0,1,2,3`, unlike the uncore files.
- Risks:
  - `WALK_ACTIVE` vs `WALK_PENDING` semantics are similar-looking but materially different in formulas.
  - `WALK_COMPLETED` counts completed walks regardless of fault outcome, so it is not a pure “successful translation” count.
  - The file exposes demand load/store and code fetch separately; collapsing them in analysis would lose meaning.
- Study notes:
  - This file is a clean example of perf’s raw-event layer supporting later “fraction of cycles” derived metrics.
  - The page-size split is especially important because the Tiger Lake metric formulas attribute 4K vs huge-page costs separately.
