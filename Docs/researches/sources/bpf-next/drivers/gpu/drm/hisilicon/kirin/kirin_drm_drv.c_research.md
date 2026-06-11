# Research: sources/bpf-next/drivers/gpu/drm/hisilicon/kirin/kirin_drm_drv.c

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/hisilicon/kirin/kirin_drm_drv.c`
- Purpose: generic Kirin DRM master driver that allocates the DRM device, initializes planes/CRTC via `kirin_drm_data`, binds component outputs, and manages KMS lifecycle.
- Important symbols/config: `kirin_drm_private` stores one CRTC, up to two planes, and opaque hardware context; `kirin_drm_private_init()` delegates almost all hardware specifics through function pointers in `struct kirin_drm_data`.
- Dependencies: component framework, OF graph helpers, DRM core/atomic/vblank/helpers, hardware profile from `ade_driver_data`.
- Integration role: reusable framework for Kirin display controllers plus external components like DSI.
- Risks/study notes: `max_height` is set from `config_max_width`, likely a typo; `crtc->port` assignment stores a node after `of_node_put(port)`, which merits careful ownership review.
