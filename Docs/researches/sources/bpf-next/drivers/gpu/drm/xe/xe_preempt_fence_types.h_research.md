# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_preempt_fence_types.h

Source group: `group-001841-cce9faf8664b`
Grouped report: `Docs/researches/groups/group-001841-cce9faf8664b_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_preempt_fence_types.h`
- Purpose: structure layout for preempt fences.
- Important symbols: `struct xe_preempt_fence { dma_fence base, link, q, preempt_work, lock, error }`.
- Dependencies/integration: backing storage for preempt-fence API.
- Risks/study notes: `link` is only for unarmed bookkeeping; after arming, fence sequencing is owned by DMA-fence semantics.
