# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/jaketown/virtual-memory.json

Source group: `group-004504-95cf1ac0c5a5`
Grouped report: `Docs/researches/groups/group-004504-95cf1ac0c5a5_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/jaketown/virtual-memory.json`
- Purpose: core PMU event aliases for TLB and page-walk behavior, covering DTLB load/store misses, ITLB misses/flushes, EPT walk cycles, and TLB flush activity.
- Important symbols/configuration: all events use `EventCode` plus `UMask` and provide `SampleAfterValue`, which is sampling guidance for perf. The main families are `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, `ITLB.ITLB_FLUSH`, `TLB_FLUSH.*`, and `EPT.WALK_CYCLES`. `WALK_DURATION` metrics are cycle counters, while `MISS_CAUSES_A_WALK`, `WALK_COMPLETED`, and `STLB_HIT` are occurrence counters.
- Dependencies: depends on generic/core PMU support rather than a named uncore `Unit`; unlike the uncore files, there is no `Unit` field here. Consumers must distinguish architected alias semantics from raw-event mechanics.
- Integration role: complements the uncore catalogs with front-end/address-translation visibility. These events are used to diagnose translation misses, page-walk overhead, nested-translation cost (`EPT`), and flush-related disruption.
- Risks: the file is intentionally minimal and omits richer context such as page size split, privilege level, or request source beyond the event name. `SampleAfterValue` is advisory, not semantics, so tooling must not treat it as part of the hardware definition.
- Study notes: the useful pattern is miss -> walk -> walk duration. For both DTLB and ITLB, `STLB_HIT` identifies second-level TLB rescue cases, while `MISS_CAUSES_A_WALK` and `WALK_COMPLETED` separate initiated walks from completed ones. `EPT.WALK_CYCLES` is the standout virtualization-specific signal in this file.
