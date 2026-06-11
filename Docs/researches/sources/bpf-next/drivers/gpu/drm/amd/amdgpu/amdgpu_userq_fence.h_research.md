# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_userq_fence.h

Source group: `group-001331-5709d7636169`
Grouped report: `Docs/researches/groups/group-001331-5709d7636169_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_userq_fence.h`
- Purpose: declares the userq fence object model and exported fence/ioctl helpers.
- Important symbols: `struct amdgpu_userq_fence` embeds `dma_fence`, a per-fence spinlock, link node, primary `fence_drv`, and an array of retained older drivers; `struct amdgpu_userq_fence_driver` owns seq64 VA/GPU/CPU addresses, fence list, timeline name, and `kref`.
- Dependency surface: depends directly on `amdgpu_userq.h`, so queue structures and fence structures are mutually aware.
- Integration role: makes the fence timeline a first-class AMDGPU-private synchronization backend used by user-mode queue signaling/wait ioctls.
- Risks: lock ordering matters because both fence-local locks and `fence_list_lock` exist; API exposes `destroy` directly as a `kref` callback, so misuse outside refcount paths would be hazardous.
- Study notes: the header clarifies the intended ownership model better than the `.c`: queue owns one current `fence_drv`, fences take refs, and exported wait info may retain older drivers.
