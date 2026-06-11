# Research: sources/bpf-next/include/drm/drm_plane_helper.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/drm_plane_helper.h`
Purpose: thin helper layer for non-atomic primary-plane implementations. Important symbols: `drm_plane_helper_update_primary`, `drm_plane_helper_disable_primary`, `drm_plane_helper_destroy`, and `DRM_PLANE_NON_ATOMIC_FUNCS`. Dependencies: basic plane/CRTC/framebuffer types only. Integration role: gives legacy drivers a default `drm_plane_funcs` initializer; risk is mainly architectural, since the header explicitly marks non-atomic interfaces deprecated. Study notes: if modernizing code, treat this as compatibility glue to remove rather than extend.
