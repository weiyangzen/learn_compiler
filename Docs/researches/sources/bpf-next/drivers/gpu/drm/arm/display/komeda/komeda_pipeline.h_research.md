# Research: sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_pipeline.h

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_pipeline.h`
- Purpose: main internal model for Komeda components, component state, pipeline state, data-flow config, and function contracts.
- Important symbols/configuration: component ID enum, masks like `KOMEDA_PIPELINE_LAYERS`, structs for every component/state type, `struct komeda_data_flow_cfg`, `struct komeda_pipeline_funcs`, many exported builder/update helpers.
- Dependencies/integration: this is the core internal API between pipeline-state construction, plane/CRTC atomic check code, and chip backends.
- Risks/study notes: understanding `komeda_component_state` input-tracking fields (`active_inputs`, `changed_active_inputs`, `affected_inputs`) is essential; they drive dirty update behavior and disable sequencing.
