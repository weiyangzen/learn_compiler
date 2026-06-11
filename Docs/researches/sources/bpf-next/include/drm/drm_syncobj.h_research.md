# Research: sources/bpf-next/include/drm/drm_syncobj.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/drm_syncobj.h`
Purpose: DRM sync object wrapper around `dma_fence` and fence chains. Important symbols: `drm_syncobj` with refcount, RCU-protected fence pointer, callback/eventfd lists, `drm_syncobj_get/put`, `drm_syncobj_fence_get`, lookup/find/create/get-handle/get-fd helpers, fence replacement, and point addition for timeline behavior. Dependencies: `dma_fence`, `dma_fence_chain`, RCU, files, DRM file objects. Integration role: this is the kernel object behind syncobj UAPI, enabling imported/exported and timeline-style synchronization; risks are fence replacement races, RCU usage, and consistent point/timeline semantics. Study notes: separate “syncobj lifetime” from “current fence lifetime”.
