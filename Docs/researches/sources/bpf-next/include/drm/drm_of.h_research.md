# Research: sources/bpf-next/include/drm/drm_of.h

Source group: `group-003718-f390a911594f`
Grouped report: `Docs/researches/groups/group-003718-f390a911594f_research.md`

## `sources/bpf-next/include/drm/drm_of.h`
- Purpose: device-tree helpers for DRM pipelines, panel/bridge discovery, component matching, LVDS dual-link interpretation, lane counting, and optional DSI-bus lookup.
- Important symbols: `drm_of_find_possible_crtcs`, `drm_of_component_probe`, `drm_of_encoder_active_endpoint`, `drm_of_find_panel_or_bridge`, LVDS helpers, data-lane-count helpers, `drm_of_get_dsi_bus()`, and `drm_of_panel_bridge_remove()`.
- Dependencies/configuration: behavior is heavily compile-time gated by `CONFIG_OF`, `CONFIG_DRM_PANEL_BRIDGE`, and `CONFIG_DRM_MIPI_DSI`. When disabled, most helpers inline to `-EINVAL` or empty stubs.
- Integration role: this is the common glue between OF graph descriptions and DRM object wiring, especially for bridge/panel/component-based drivers.
- Risks/study notes: many helpers silently degrade to stubs depending on Kconfig, so call sites must handle `-EINVAL`/`ERR_PTR` cleanly. `drm_of_panel_bridge_remove()` performs remote-node lookup and bridge ref management inline, so error handling around absent graph links matters.
