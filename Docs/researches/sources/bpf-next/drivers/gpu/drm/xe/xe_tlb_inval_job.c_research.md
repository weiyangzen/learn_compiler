# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_tlb_inval_job.c

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_tlb_inval_job.c`
- Purpose: Wraps range TLB invalidation work as dependency-scheduled jobs, including optional page reclaim list (PRL) embedding.
- Important symbols/config: `struct xe_tlb_inval_job`, `xe_tlb_inval_job_create()`, `xe_tlb_inval_job_add_page_reclaim()`, `xe_tlb_inval_job_alloc_dep()`, `xe_tlb_inval_job_push()`, and refcounted destruction. Jobs run `xe_tlb_inval_range()` on the embedded invalidation fence.
- Dependencies/integration/risk/study: Integrates with dep scheduler, exec queues, migrate locking, VM refs, runtime PM, and PRL BO creation. Risk/study point: `push()` assumes dependency storage was preallocated for unsignaled fences, and intentionally exposes the DRM scheduler finished fence instead of the TLB fence to enable fence squashing in higher layers.
