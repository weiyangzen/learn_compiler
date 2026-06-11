# Research: sources/bpf-next/include/trace/events/vmalloc.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/events/vmalloc.h`
- Purpose: debug tracepoints around vmap allocation, lazy purge, and no-flush free paths.
- Important symbols/config: `alloc_vmap_area`, `purge_vmap_area_lazy`, and `free_vmap_area_noflush` expose address/range/count bookkeeping.
- Dependencies/integration: MM/vmalloc code can emit these to explain allocator behavior and lazy flushing thresholds.
- Risks/study notes: prints expose raw virtual addresses and lazy counters; useful for allocator pathology analysis, not for stable ABI beyond field names.
