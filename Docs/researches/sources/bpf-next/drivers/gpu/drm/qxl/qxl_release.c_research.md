# Research: sources/bpf-next/drivers/gpu/drm/qxl/qxl_release.c

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_release.c`
- Release/fence subsystem managing host-owned command completions, suballocated release BOs, reservation of dependent BOs, and DMA fence signaling.
- Important symbols: `qxl_alloc_release_reserved()`, `qxl_alloc_surface_release_reserved()`, `qxl_release_list_add()`, `qxl_release_reserve_list()`, `qxl_release_map()/unmap()`, `qxl_release_fence_buffer_objects()`, `qxl_release_free()`.
- Dependencies: idr, drm_exec, DMA fences, BO helpers, and the release ring semantics from the QXL ABI.
- Integration role: every command submission uses a `qxl_release` to hold command memory, track referenced BOs, and signal completion back into dma-resv.
- Risks/study notes: suballocation uses fixed 256-byte / 128-byte slots per page and assumes command sizes fit; fence contexts are synthesized with high bits set, with an in-code warning that real dma-buf export would break this assumption.
