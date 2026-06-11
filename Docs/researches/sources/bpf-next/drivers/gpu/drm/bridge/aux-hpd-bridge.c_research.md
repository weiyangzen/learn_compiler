# Research: sources/bpf-next/drivers/gpu/drm/bridge/aux-hpd-bridge.c

Source group: `group-001614-27c4170704da`
Grouped report: `Docs/researches/groups/group-001614-27c4170704da_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/aux-hpd-bridge.c`
- Purpose: auxiliary-device-backed terminal DRM bridge that only provides HPD signaling, intended for DP connectors bridged out of another device.
- Important symbols/configuration: `devm_drm_dp_hpd_bridge_alloc()`, `devm_drm_dp_hpd_bridge_add()`, `drm_dp_hpd_bridge_register()`, `drm_aux_hpd_bridge_notify()`, and `drm_aux_hpd_bridge_probe()`.
- Dependencies: auxiliary bus, OF nodes, DRM bridge core and HPD notification API.
- Integration role: alloc/register helpers let another driver create a DisplayPort bridge endpoint and later push connection changes through `drm_bridge_hpd_notify()`.
- Risks: only HPD is modeled; there is no EDID or attach-to-next-bridge behavior, and attach succeeds only for `DRM_BRIDGE_ATTACH_NO_CONNECTOR`.
- Study notes: the bridge type comes from the auxiliary ID table; in this file the only supported type is `DRM_MODE_CONNECTOR_DisplayPort`.
