# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/ovly507e.c

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/ovly507e.c`
Implements the earliest overlay DMA window backend. `ovly507e_image_set()` and `ovly507e_scale_set()` emit `NV507E` methods; `ovly507e_acquire()` uses DRM plane-state validation and stores framebuffer bytes-per-pixel into `asyh->ovly.cpp`; `ovly507e_new_()` allocates the plane/channel and initializes notifier/semaphore offsets. Dependencies include `base507c_*` shared notification/update helpers and DRM fourcc. Risk: `SURFACE_SET_STORAGE` writes `PITCH` twice, implying field overlap by macro reuse and making correctness highly dependent on hardware bit definitions.
