# Research: sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front_gem.h

Source group: `group-001846-8a9b55e4a612`
Grouped report: `Docs/researches/groups/group-001846-8a9b55e4a612_research.md`

## `sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front_gem.h`
- Purpose: GEM helper declarations for the Xen frontend.
- Important symbols: create/import/get-pages/get-sg-table/free/vmap/vunmap APIs.
- Dependencies: forward declarations for DRM, DMA-BUF, SG, and `iosys_map`.
- Integration role: shared by frontend core and DRM driver hooks.
- Risks: none in the header.
- Study notes: the API surface makes PRIME support first-class.
