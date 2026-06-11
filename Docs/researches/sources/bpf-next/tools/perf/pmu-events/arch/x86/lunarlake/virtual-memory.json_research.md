# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/virtual-memory.json

Source group: `group-004508-ee2e4bdab43b`
Grouped report: `Docs/researches/groups/group-004508-ee2e4bdab43b_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/virtual-memory.json`
- Purpose: Lunarlake TLB/page-walk/translation-miss PMU definitions for load, store, and instruction sides.
- Important symbols/config: `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB*`, `PAGE_WALKER_LOADS.*`, `LD_BLOCKS.DTLB_MISS`, `LD_HEAD.DTLB_MISS*`, and `TLB_FLUSHES.STLB_ANY`; many names exist in both `cpu_atom` and `cpu_core` forms with different event codes.
- Dependencies/integration: depends on PMH/page-walk machinery and page-size-aware accounting; descriptions explicitly mention completed walks, active walk cycles, outstanding walk depth, STLB hits, and faults/EPT inclusion in some atom events.
- Risks: same symbolic name can map to different encodings/semantics across units; walk counts may include page faults and prefetch-related activity, so they are not pure “application miss” counters.
- Study notes: separate the data-side load/store families from instruction-side ITLB families; `*_WALK_ACTIVE` is cycle-based, `*_WALK_PENDING` is depth-per-cycle, and `*_WALK_COMPLETED*` is occurrence-based.
