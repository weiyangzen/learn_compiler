# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt37700f.c

Source group: `group-001763-ba4d109872d0`
Grouped report: `Docs/researches/groups/group-001763-ba4d109872d0_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt37700f.c`
- Purpose: Generated DRM driver for a Tianma panel using NT37700F, exposing one 1080x2160@60 mode and a DCS backlight.
- Important symbols/config: `nt37700f_tianma_panel_switch_page()` emits the vendor page-select sequence; panel state is minimal: one regulator named `power`, one reset GPIO, one DSI device.
- Dependencies/integration: DRM panel is initialized manually with `drm_panel_init()`, not `devm_drm_panel_alloc()`. Brightness is read/written with 16-bit DCS large-brightness commands and temporarily disables LPM for transport.
- Risks: Only one power rail is modeled; if hardware needs more rails or delays, this driver depends on board-level abstraction. The command script is short but still opaque vendor programming.
- Study notes: `prepare()` enables supply, toggles reset, runs `nt37700f_tianma_on()`, and leaves reset asserted high on failure. `get_modes()` delegates to `drm_connector_helper_get_modes_fixed()`, so mode handling is intentionally static.
