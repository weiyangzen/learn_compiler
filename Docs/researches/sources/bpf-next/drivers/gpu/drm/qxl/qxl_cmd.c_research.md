# Research: sources/bpf-next/drivers/gpu/drm/qxl/qxl_cmd.c

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_cmd.c`
- Implements ring-buffer push/pop logic plus host I/O commands, surface lifecycle, and garbage collection of completed releases.
- Important symbols: `qxl_ring_create()/push()/pop()/check_idle()`, `qxl_io_*` helpers, `qxl_surface_id_alloc()/dealloc()`, `qxl_hw_surface_alloc()/dealloc()`, `qxl_garbage_collect()`.
- Dependencies: QXL shared-memory ABI from `qxl_dev.h`, BO helpers from `qxl_object.*`, release tracking from `qxl_release.*`, wait queues, idr, and DMA reservation fences.
- Integration role: this is the command transport between DRM-side object state and the virtual device’s RAM/IO protocol.
- Risks/study notes: ring indexing uses `idx = prod & (n_elements - 1)`, so ring sizes must stay power-of-two; I/O waits can block up to 5 seconds; surface-ID reaping uses eviction plus fence waits and is a key pressure path when host surface slots are exhausted.
