# Research: sources/bpf-next/arch/powerpc/platforms/pseries/rtas-work-area.c

Source group: `group-000851-ee88c56dfae8`
Grouped report: `Docs/researches/groups/group-000851-ee88c56dfae8_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/rtas-work-area.c`
- Purpose: provides a small allocator for RTAS-addressable work areas, with an early-boot single-buffer fallback and a later genalloc+mempool-backed arena.
- Key symbols/config: arena sizing is fixed at `RTAS_WORK_AREA_MAX_ALLOC_SZ * 2`; allocations serialize through a mutex plus `wait_event()` for FCFS behavior; descriptors come from a mempool, while actual buffers come from a page-aligned reserved arena. Early boot uses one static 4K buffer.
- Dependencies/integration/risk: depends on memblock reservation, `gen_pool`, `mempool`, and RTAS function availability checks in `rtas_work_area_reserve_arena()`. Study notes: oversized requests are only WARNed, not hard-failed in the internal allocator; callers rely on wrapper-side compile-time checks.
