# Research: sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_drv.c

Source group: `group-001801-411ae6d1e3c1`
Grouped report: `Docs/researches/groups/group-001801-411ae6d1e3c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_drm_drv.c`
- Purpose: top-level Rockchip DRM master driver, responsible for building the component graph, initializing mode config and vblank, managing shared IOMMU/DMA context, registering the DRM device, and orchestrating all subdrivers.
- Important symbols: `rockchip_drm_dma_attach_device()/detach_device()/init_device()`, `rockchip_drm_init_iommu()`, `rockchip_drm_bind()/unbind()`, `rockchip_drm_encoder_set_crtc_endpoint_id()`, `rockchip_drm_endpoint_is_subdriver()`, `rockchip_drm_match_add()`, `rockchip_drm_init()/fini()`.
- Integration role: this is the master component driver for `rockchip,display-subsystem`; every encoder/bridge file above plugs into the subdriver list assembled here.
- Dependencies: DRM core/fbdev/GEM DMA helpers, component framework, OF graph, aperture removal, IOMMU APIs, Rockchip GEM/fb/mode-config helpers, platform driver registration.
- Notable behavior: subdrivers are registered first, then the display-subsystem master binds them via component matching. Preferred VOP ordering is encoded in `rockchip_drm_match_preferred[]`. IOMMU setup is deferred until subcomponents are bound so a suitable DMA/IOMMU device can be discovered.
- Risks: shared global `rockchip_sub_drivers[]` ordering matters for component matching and endpoint classification. IOMMU attach logic has ARM-specific compatibility branches. `rockchip_drm_encoder_set_crtc_endpoint_id()` leaks topology assumptions into multiple encoder drivers.
- Study notes: this file explains the overall architecture of the Rockchip DRM stack in this subset: a master DRM device plus many bridge/output-specific component subdrivers.
