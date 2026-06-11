# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/virtual-memory.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/virtual-memory.json`
Defines Alder Lake virtual-memory PMU events spanning both `cpu_core` and `cpu_atom` units. Important symbols are DTLB/ITLB miss families (`STLB_HIT`, `WALK_ACTIVE`, `WALK_COMPLETED_*`, `WALK_PENDING`), `LD_HEAD.DTLB_MISS_AT_RET`, and deprecated `MEM_UOPS_RETIRED.DTLB_MISS*` aliases that redirect to `STLB_MISS*`; configuration fields such as `EventCode`, `UMask`, `CounterMask`, `Unit`, `Data_LA`, and `Deprecated` are the hardware mapping. It integrates with perf’s event database and feeds higher-level metrics that reference TLB/page-walk stalls. Risks: same event names appear with different encodings by `Unit` (`cpu_core` vs `cpu_atom`), `WALK_ACTIVE` and `WALK_PENDING` share encodings but differ semantically via counter mask/text, and deprecated aliases must not be preferred in new metric formulas. Study notes: track page size splits (`1G`, `2M/4M`, `4K`) and note that atom/core coverage is asymmetric.
