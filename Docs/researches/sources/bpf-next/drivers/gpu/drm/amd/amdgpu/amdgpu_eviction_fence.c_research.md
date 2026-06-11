# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_eviction_fence.c

Source group: `group-001324-5df64c7cee37`
Grouped report: `Docs/researches/groups/group-001324-5df64c7cee37_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_eviction_fence.c`
- Purpose: eviction-fence manager for BOs associated with user queues, coordinating queue eviction/suspend/resume through `dma_fence`.
- Important symbols/config: `amdgpu_eviction_fence_ops` exposes a custom fence type whose `enable_signaling` queues `suspend_work`. `amdgpu_evf_mgr_rearm()` allocates a new fence context/sequence point and attaches the new fence to all locked objects in a `drm_exec`.
- Core flow: when an eviction fence becomes signaled-needed, `amdgpu_eviction_fence_suspend_worker()` takes `userq_mutex`, begins fence signaling, gets the current fence, evicts user queues, signals the fence while still holding the mutex, then schedules immediate resume work unless shutting down.
- BO integration: `amdgpu_evf_mgr_attach_fence()` validates BO placement and adds the eviction fence to the BO reservation object as `DMA_RESV_USAGE_BOOKKEEP`; `detach_fence()` replaces same-context bookkeep fences with a stub fence.
- Dependencies: `dma_fence`, `drm_exec`, TTM validate, reservation objects, and AMDGPU user-queue manager operations.
- Risks/study notes: comments document lock-order assumptions: fence pointer updates under VM reservation lock, signaling under `userq_mutex`. Shutdown/flush behavior depends on workqueue draining and fence wait ordering; breaking those invariants risks resuming queues against the wrong fence generation.
