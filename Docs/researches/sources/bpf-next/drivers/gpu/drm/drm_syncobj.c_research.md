# Research: sources/bpf-next/drivers/gpu/drm/drm_syncobj.c

Source group: `group-001636-8f58b2d95908`
Grouped report: `Docs/researches/groups/group-001636-8f58b2d95908_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_syncobj.c`
- Purpose: full DRM syncobj implementation, covering binary and timeline syncobjs, fd/handle import-export, waits, eventfd signaling, transfers, resets/signals, and query ioctls.
- Important symbols: object/handle lifecycle `drm_syncobj_create()`, `drm_syncobj_find()`, `drm_syncobj_get_handle()/get_fd()`, `drm_syncobj_open()/release()`; fence mutation via `drm_syncobj_replace_fence()` and `drm_syncobj_add_point()`; wait machinery around `syncobj_wait_entry`, `drm_syncobj_find_fence()`, `drm_syncobj_array_wait_timeout()`; eventfd integration with `syncobj_eventfd_entry`.
- Dependencies/integration/risks: depends heavily on dma-fence, dma-fence-chain timelines, sync_file, anon inodes, eventfd, xarray handle tables, and many DRM_SYNCOBJ ioctl flags. Study the distinction between binary point `0` semantics and timeline points, plus wait-for-submit vs wait-available behavior. Risk is high because of concurrency/refcount complexity: callback lists under `syncobj->lock`, chain lookup semantics, user copy paths, and subtle behavior when a timeline point is already signaled or not yet materialized.
