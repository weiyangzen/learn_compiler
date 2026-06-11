# Research: sources/bpf-next/drivers/gpu/drm/display/drm_bridge_connector.c

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/display/drm_bridge_connector.c`
- Purpose: generic DRM connector implementation that wraps a whole bridge chain and delegates EDID/detect/HPD/audio/CEC/HDMI infoframe responsibilities to the appropriate bridge(s).
- Important symbols/config: `struct drm_bridge_connector` caches the last relevant bridge for EDID/HPD/detect/modes/HDMI/audio/CEC; connector funcs implement detect/hotplug/debugfs/reset; helper funcs implement mode discovery and HDMI atomic checks; `drm_bridge_connector_init()` scans the bridge chain, validates op/func consistency, initializes either plain or HDMI-aware connector state, attaches optional HDMI audio/CEC infrastructure, sets polling mode, orientation, and HDCP property.
- Dependencies/integration/risk/study notes: depends on bridge op flags being accurate and on downstream bridge funcs meeting strict contracts; integration role is the common terminator for bridge chains used by drivers like `ti-sn65dsi86`; main risks are complex validation/selection logic, `-EBUSY` if multiple bridges advertise overlapping capabilities, and subtle behavior changes based on bridge ordering in the chain.
