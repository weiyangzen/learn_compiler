# Research: sources/bpf-next/drivers/gpu/drm/arm/Kconfig

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/Kconfig`
- Purpose: top-level DRM ARM device menu for selecting ARM display drivers.
- Important symbols/configuration: `DRM_HDLCD`, `DRM_HDLCD_SHOW_UNDERRUN`, `DRM_MALI_DISPLAY`; dependencies on `DRM`, `OF`, architecture guards, `COMMON_CLK`; selects `DRM_CLIENT_SELECTION`, `DRM_KMS_HELPER`, `DRM_GEM_DMA_HELPER`, and `VIDEOMODE_HELPERS` where needed.
- Dependencies/integration: pulls in `drivers/gpu/drm/arm/display/Kconfig`, so Komeda config is nested under this menu.
- Risks/study notes: Kconfig `select` usage means enabling these drivers implicitly enables core DRM helpers; review this when trimming kernel configs or debugging unexpected symbol enablement.
