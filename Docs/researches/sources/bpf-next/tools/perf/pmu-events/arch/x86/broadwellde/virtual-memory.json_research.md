# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/virtual-memory.json

Source group: `group-004469-217e0a3f2934`
Grouped report: `Docs/researches/groups/group-004469-217e0a3f2934_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/virtual-memory.json`
- Purpose: core PMU event aliases for translation and page-walk behavior on Broadwell-DE, covering DTLB/ITLB misses, STLB hits, completed walks by page size, walk duration, EPT walks, page-walker cache hit levels, and TLB flushes.
- Important symbols/configuration: `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, and `ITLB_MISSES.*` all reuse shared `EventCode`s with different `UMask`s; many include `SampleAfterValue` tuning hints and `Errata` tags such as `BDM69` and `BDM98`. `PAGE_WALKER_LOADS.*` splits walker fetch sources across L1/L2/L3/memory and DTLB vs ITLB. `TLB_FLUSH.*` and `ITLB.ITLB_FLUSH` expose invalidation activity. `EPT.WALK_CYCLES` is the virtualization-specific entry.
- Dependencies: depends on generic perf event alias loading plus Broadwell-DE core PMU semantics. `Errata` fields are important metadata dependencies for consumers that need to qualify confidence in these counters.
- Integration role: this file connects user-visible VM/TLB diagnostics to raw core PMU encodings, enabling perf to surface not just miss counts but where the recovery cost landed: STLB hit, walk completed, walk duration, and walker cache level.
- Risks: several public descriptions appear to have copy-paste wording errors, especially some ITLB entries that still say “store misses in all DTLB levels”. The errata annotations indicate the hardware counts may have known caveats; any analysis pipeline that ignores `Errata` risks overconfidence.
- Study notes: the useful pattern is hierarchical. First separate misses that stop at STLB from those that trigger walks. Then distinguish walk count from walk duration. Finally use `PAGE_WALKER_LOADS.*` to attribute walk latency to cache level versus memory, and `EPT.WALK_CYCLES` only when virtualization is relevant.
