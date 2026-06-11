# Research: sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front_cfg.h

Source group: `group-001846-8a9b55e4a612`
Grouped report: `Docs/researches/groups/group-001846-8a9b55e4a612_research.md`

## `sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front_cfg.h`
- Purpose: defines Xen frontend configuration structures.
- Important symbols: `XEN_DRM_FRONT_MAX_CRTCS`, `struct xen_drm_front_cfg_connector`, `struct xen_drm_front_cfg`.
- Dependencies: `linux/types.h`.
- Integration role: stores parsed XenStore connector geometry and whether dumb buffers are backend-allocated.
- Risks: fixed maximum of four CRTCs/connectors.
- Study notes: `front_info` is embedded back into the config struct, so config carries both parsed data and context.
