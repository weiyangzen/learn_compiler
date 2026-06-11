# Research: sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_wb_connector.c

Source group: `group-001611-7827dee3f1a2`
Grouped report: `Docs/researches/groups/group-001611-7827dee3f1a2_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_wb_connector.c`
Implements Komeda DRM writeback connector/encoder glue: `komeda_wb_init_data_flow()` derives writeback flow from the compositor output, `komeda_wb_encoder_atomic_check()` validates active CRTC/writeback job and suppresses needless full modesets when only the writeback connector changed, and `komeda_wb_connector_add()` registers formats and color capabilities from the writeback layer/improc. Dependencies are DRM writeback helpers plus Komeda pipeline builders such as `komeda_build_wb_data_flow()` and `komeda_complete_data_flow_cfg()`. Risk/study notes: mode enumeration is intentionally empty, connector always reports connected, and correctness depends on unseen Komeda data-flow builders and layer format tables.
