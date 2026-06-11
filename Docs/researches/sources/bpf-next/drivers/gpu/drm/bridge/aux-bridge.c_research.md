# Research: sources/bpf-next/drivers/gpu/drm/bridge/aux-bridge.c

Source group: `group-001614-27c4170704da`
Grouped report: `Docs/researches/groups/group-001614-27c4170704da_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/aux-bridge.c`
- Purpose: creates a transparent DRM bridge as an auxiliary device, mainly to insert a bridge node into a chain without adding behavior.
- Important symbols/configuration: `drm_aux_bridge_register()`, auxiliary-device lifetime helpers, `struct drm_aux_bridge_data`, and `drm_aux_bridge_attach()`.
- Dependencies: auxiliary bus, OF node propagation, DRM bridge core, `devm_drm_of_get_bridge()`.
- Integration role: probe resolves the downstream bridge from DT and exposes a pass-through bridge that simply re-attaches the encoder to `next_bridge` with `DRM_BRIDGE_ATTACH_NO_CONNECTOR`.
- Risks: it deliberately implements almost nothing beyond attach, so HPD/EDID/mode handling must come entirely from neighboring bridges.
- Study notes: `bridge.interlace_allowed` and `bridge.ycbcr_420_allowed` are force-enabled to avoid constraining downstream capability.
