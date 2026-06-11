# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/virtual-memory.json

Source group: `group-004478-6ffb7901ecdc`
Grouped report: `Docs/researches/groups/group-004478-6ffb7901ecdc_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/virtual-memory.json`
- Purpose: TLB/page-walk/EPT-related event catalog for Elkhart Lake.
- Important symbols/configuration: families are `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB*`, `EPT.*`, `LD_BLOCKS.DTLB_MISS`, and PEBS-capable `MEM_UOPS_RETIRED.DTLB_MISS*`. Events split completed walks by page size and include `WALK_PENDING` occupancy counters.
- Dependencies/integration: complements frontend/cache/pipeline views by exposing address-translation costs and virtualization-specific EPT activity.
- Risks: pending-walk counters are occupancy-like, while walk-completed counters are event-like; mixing them without normalization can mislead. EPT events are only meaningful in virtualization contexts.
- Study notes: this file is structured symmetrically across load/store/instruction translations, which makes it useful for comparing where translation pressure originates.
