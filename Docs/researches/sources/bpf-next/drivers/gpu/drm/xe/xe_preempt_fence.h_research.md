# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_preempt_fence.h

Source group: `group-001841-cce9faf8664b`
Grouped report: `Docs/researches/groups/group-001841-cce9faf8664b_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_preempt_fence.h`
- Purpose: public API for allocation/arming plus helpers to move unarmed fences through lists.
- Important symbols: create/alloc/free/arm prototypes, `to_preempt_fence()`, `xe_preempt_fence_link()`, `to_preempt_fence_from_link()`, `xe_fence_is_xe_preempt()`.
- Dependencies/integration: used by VM/preemption paths that stage then arm fences later.
- Risks/study notes: lifecycle is split: unarmed fences must be freed manually, armed fences become normal DMA-fence objects released via `dma_fence_put()`.
