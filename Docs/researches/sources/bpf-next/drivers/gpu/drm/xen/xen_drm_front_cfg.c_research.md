# Research: sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front_cfg.c

Source group: `group-001846-8a9b55e4a612`
Grouped report: `Docs/researches/groups/group-001846-8a9b55e4a612_research.md`

## `sources/bpf-next/drivers/gpu/drm/xen/xen_drm_front_cfg.c`
- Purpose: reads XenStore configuration describing backend buffer allocation mode and connector resolutions.
- Important symbols: `cfg_connector()` parses `<path>/<index>/resolution`; `xen_drm_front_cfg_card()` iterates up to `XEN_DRM_FRONT_MAX_CRTCS`, sets `cfg->be_alloc`, and counts valid connectors.
- Dependencies: XenBus read/scanf helpers, display interface field names, and frontend info/config structs.
- Integration role: early configuration stage before event channels and DRM/KMS initialization.
- Risks: connector discovery stops on first parse failure, so sparse connector numbering is not supported here; invalid or missing resolution zeros fields and returns `-EINVAL`.
- Study notes: no mode negotiation exists here, only one fixed resolution per connector sourced from XenStore.
