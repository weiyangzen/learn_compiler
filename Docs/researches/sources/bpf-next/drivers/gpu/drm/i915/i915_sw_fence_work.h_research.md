# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_sw_fence_work.h

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_sw_fence_work.h`
- Purpose: declarations for dma-fence-backed work items chained by SW fences.
- Important symbols/config: `struct dma_fence_work_ops`, `struct dma_fence_work`, `DMA_FENCE_WORK_IMM`, init/chain APIs, `dma_fence_work_commit()` and `dma_fence_work_commit_imm()`.
- Dependencies/integration: thin convenience layer over [`i915_sw_fence.h`](#sourcesbpf-nextdriversgpudrmi915i915_sw_fenceh) and kernel workqueues.
- Risks/study notes: `commit_imm()` is only safe before publication and while no other thread can add async waits; the comment explicitly warns about wrong-context execution otherwise.
