# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/virtual-memory.json

Source group: `group-004531-94cfb787ba54`
Grouped report: `Docs/researches/groups/group-004531-94cfb787ba54_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/virtual-memory.json`
- Purpose: Snow Ridge X core virtual-memory/TLB event table for DTLB/ITLB misses, STLB hits, page-walk completion/pending, EPT activity, and retired memory ops with TLB misses.
- Important symbols/config: Major families are `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, `EPT.*`, `LD_BLOCKS.DTLB_MISS`, and `MEM_UOPS_RETIRED.DTLB_MISS*`. Page-size-specific split uses distinct `UMask` values for `4K`, `2M_4M`, and `1G`. Some retired-memory entries set `PEBS: 1` and `Data_LA: 1`.
- Dependencies/integration: Depends on precise-event support and data-address sampling metadata for PEBS-capable events; integrates with frontend/cache analysis because ITLB and DTLB misses can explain fetch or retired-memory stalls measured elsewhere.
- Risks/study notes: `WALK_PENDING` counters are occupancy-style per-cycle counts, not walk counts. `SampleAfterValue` differs widely, suggesting different profiling cost/rarity expectations. EPT entries are virtualization-specific; consumers must not treat them as generic host-only TLB activity.
