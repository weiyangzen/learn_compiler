# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_eviction_fence.h

Source group: `group-001324-5df64c7cee37`
Grouped report: `Docs/researches/groups/group-001324-5df64c7cee37_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_eviction_fence.h`
- Purpose: type definitions and API for the eviction-fence subsystem.
- Important symbols/config: `struct amdgpu_eviction_fence` wraps `dma_fence` plus a per-task `timeline_name`; `struct amdgpu_eviction_fence_mgr` stores fence context/sequence, current RCU-protected fence pointer, suspend work item, and shutdown flag.
- Concurrency notes: header explicitly documents that `ev_fence` is only updated under the VM reservation lock and only signaled under the userq mutex.
- Integration role: inline `amdgpu_evf_mgr_get_fence()` provides safe RCU lookup for current fence generation; remaining functions cover attach/rearm/detach/init/shutdown/flush/fini.
- Risks/study notes: the RCU accessor is central; callers must still manage lifetime with `dma_fence_put()`.
