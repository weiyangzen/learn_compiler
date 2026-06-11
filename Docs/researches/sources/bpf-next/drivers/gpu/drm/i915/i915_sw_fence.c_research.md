# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_sw_fence.c

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_sw_fence.c`
- Purpose: internal N:M software-fence implementation for asynchronous dependency chaining and completion fan-out.
- Important symbols/config: fence debug-object support, completion path `__i915_sw_fence_complete()`, await helpers for SW fences and dma-fences, DAG cycle checking under `CONFIG_DRM_I915_SW_FENCE_CHECK_DAG`, timer-backed async dma-fence waits, reservation wait aggregation.
- Dependencies/integration: underpins `i915_request` submit/semaphore phases and `dma_fence_work`; bridges kernel wait queues with dma-fence callbacks and optional timeout/error propagation.
- Risks: correctness depends on pending-count transitions (`1` initial, `0` signaled, `-1` done), waitqueue mutation, and recursion avoidance via continuation lists. The code supports both sleeping and atomic allocation paths; fallback behavior differs materially.
- Study notes: distinguish `signaled` from `done`: signaled means completion in progress or complete, done means wakeup/free phase finished. The timer-backed dma-fence await path is important for external-fence robustness.
