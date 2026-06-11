# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_encoder.c

Source group: `group-001799-528ca70de204`
Grouped report: `Docs/researches/groups/group-001799-528ca70de204_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_encoder.c`
- Purpose: creates DRM encoders/connectors for DU outputs by discovering downstream panels or bridges from DT.
- Important symbols/configuration: `rcar_du_encoder_count_ports()` distinguishes single-port panel nodes from bridge pipelines; `rcar_du_encoder_init()` handles panel-bridge creation for DPAD, stores LVDS/DSI bridge pointers for later clock control, skips unusable LVDS outputs on Gen3, and builds a `drm_bridge_connector`.
- Dependencies/integration: uses OF graph, DRM bridge/panel helpers, and LVDS helper queries (`rcar_lvds_dual_link`, `rcar_lvds_is_connected`); outputs feed routing data in KMS/CRTC logic.
- Risks: DT topology is authoritative; missing bridge returns `-EPROBE_DEFER`, while some absent/disabled paths are silently skipped. LVDS outputs may be intentionally omitted even when their clocks are still needed elsewhere.
- Study notes: important for understanding how the abstract `routes[]` table becomes concrete DRM encoders.
