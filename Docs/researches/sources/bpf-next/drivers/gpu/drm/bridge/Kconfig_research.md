# Research: sources/bpf-next/drivers/gpu/drm/bridge/Kconfig

Source group: `group-001613-80a06ad0f601`
Grouped report: `Docs/researches/groups/group-001613-80a06ad0f601_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/Kconfig`
- Purpose: top-level Kconfig menu for DRM bridge drivers and common bridge framework options.
- Important symbols/configuration: core symbols `DRM_BRIDGE`, `DRM_PANEL_BRIDGE`, `DRM_AUX_BRIDGE`, `DRM_AUX_HPD_BRIDGE`; many per-chip `config DRM_*` entries; submenu sources additional bridge subdirectories.
- Dependencies: typically `OF`, I2C/SPI/CLK/REGMAP, and DRM helper subsystems as selected per bridge.
- Integration role: central build-time registry for bridge-family support across the DRM subsystem.
- Risks: dependency/`select` graph is large; some options default on indirectly, so build inclusion can be broader than expected.
- Study notes: `DRM_MICROCHIP_LVDS_SERIALIZER` explicitly depends on `DRM_ATMEL_HLCDC`, showing one concrete cross-subsystem bridge/controller linkage.
