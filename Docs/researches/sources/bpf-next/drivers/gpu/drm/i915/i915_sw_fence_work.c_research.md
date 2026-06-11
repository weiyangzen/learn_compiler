# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_sw_fence_work.c

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_sw_fence_work.c`
- Purpose: adapts `i915_sw_fence` chaining into a `dma_fence`-backed deferred work item.
- Important symbols/config: `fence_notify()`, `fence_work()`, `fence_complete()`, local `fence_ops`, `dma_fence_work_init()`, `dma_fence_work_chain()`.
- Dependencies/integration: combines `i915_sw_fence`, `dma_fence`, and kernel workqueues so completion of prerequisite fences can trigger synchronous or queued follow-up work while exposing a dma-fence to callers.
- Risks: reference handling is subtle: the work path grabs/releases fence refs around queued execution, and `FENCE_FREE` from the SW fence also drops a dma-fence ref. Misordering here would leak or UAF.
- Study notes: if `DMA_FENCE_WORK_IMM` is set, work executes inline in the notifier path rather than through `system_dfl_wq`.
