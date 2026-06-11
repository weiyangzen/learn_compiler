# Research: sources/bpf-next/drivers/gpu/drm/drm_of.c

Source group: `group-001634-21f1fe5a6014`
Grouped report: `Docs/researches/groups/group-001634-21f1fe5a6014_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_of.c`
Purpose: DRM helper layer for parsing Device Tree graph/topology data, component matching, panel/bridge discovery, LVDS metadata, lane-count extraction, and DSI host lookup.

Important symbols/configuration:
- CRTC/encoder graph helpers: `drm_of_crtc_port_mask()`, `drm_of_find_possible_crtcs()`.
- Component framework integration: `drm_of_component_match_add()`, `drm_of_component_probe()`.
- Encoder endpoint helper: `drm_of_encoder_active_endpoint()`.
- Panel/bridge discovery: deprecated `drm_of_find_panel_or_bridge()`.
- LVDS helpers: dual-link pixel-order functions and `drm_of_lvds_get_data_mapping()`.
- Lane-count helpers: `drm_of_get_data_lanes_count()` and `_ep()` variant.
- Under `CONFIG_DRM_MIPI_DSI`, `drm_of_get_dsi_bus()` resolves a DSI host from DT graph port 0.

Dependencies:
- Linux OF graph and component framework.
- DRM bridge, encoder, panel, CRTC, DSI APIs.
- Media bus format constants for LVDS data mapping.

Integration role:
- Connects DT graph descriptions to DRM runtime topology: CRTC masks, component bind ordering, sink/source metadata, and downstream device discovery.
- Lets drivers stay declarative and reuse common DT conventions instead of re-parsing graph properties.

Risks:
- Many helpers return `-EPROBE_DEFER`/`-ENODEV`/`-EPIPE` depending on graph state; callers need careful probe sequencing.
- `drm_of_component_probe()` assumes `ports` phandles exist and binds port components before remote encoders; missing or unavailable nodes fail early.
- LVDS dual-link helpers enforce consistent pixel-type metadata across all remote endpoints; mixed or incomplete sink descriptions fail with `-EINVAL`/`-EPIPE`.
- `drm_of_get_dsi_bus()` assumes the device’s `port@0` is the DSI input; that convention is explicit here.

Study notes:
- This file is mostly graph traversal and DT property decoding, not modeset behavior.
- The LVDS helpers are the most policy-heavy part: they translate DT string/boolean properties into concrete media-bus and dual-link ordering decisions.
- `drm_of_find_panel_or_bridge()` is marked deprecated; new code should prefer newer bridge-oriented APIs.
