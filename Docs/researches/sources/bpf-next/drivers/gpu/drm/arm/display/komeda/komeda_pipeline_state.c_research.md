# Research: sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_pipeline_state.c

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_pipeline_state.c`
- Purpose: atomic state acquisition/binding plus the full generic data-flow builder for planes, scalers, splitters, mergers, compiz, improc, timing controller, and pipeline update/disable.
- Important symbols/configuration: `komeda_component_get_state_and_set_user`, `komeda_layer_validate`, `komeda_scaler_validate`, `komeda_split_data_flow`, `komeda_build_layer_data_flow`, `komeda_build_layer_split_data_flow`, `komeda_build_wb_data_flow`, `komeda_build_display_data_flow`, `komeda_pipeline_disable/update`.
- Dependencies/integration: sits between DRM atomic state and D71 register writers; consumes format/framebuffer/clock/color-management helpers and generic pipeline topology.
- Risks/study notes: this is the highest-value file for behavior study. It contains ownership arbitration, split-scaling math, resource claiming, and the exact order in which a DRM plane/CRTC state becomes component states.
