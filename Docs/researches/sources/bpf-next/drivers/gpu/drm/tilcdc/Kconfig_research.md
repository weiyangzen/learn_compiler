# Research: sources/bpf-next/drivers/gpu/drm/tilcdc/Kconfig

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tilcdc/Kconfig`
- Purpose: build-time configuration for the TI LCDC DRM driver and legacy panel compatibility support.
- Important symbols/config: `DRM_TILCDC` selects the DMA/KMS/bridge/panel helper stack; `DRM_TILCDC_PANEL_LEGACY` gates early-boot DT overlay translation from deprecated `"ti,tilcdc,panel"` nodes.
- Dependencies/integration: the legacy option depends on OF, PM, overlay support, and `DRM_PANEL_SIMPLE`.
- Risks/study notes: enabling legacy support changes live DT behavior at boot, not just driver code paths.
