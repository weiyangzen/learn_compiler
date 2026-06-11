# Research: sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_pipeline.c

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_pipeline.c`
- Purpose: generic pipeline/component registration, assembly, lookup, destruction, and register-dump traversal.
- Important symbols/configuration: `komeda_pipeline_add/destroy`, `komeda_component_add/destroy`, `komeda_pipeline_get_component`, `komeda_pipeline_get_slave`, `komeda_assemble_pipelines`, `komeda_pipeline_dump_register`.
- Dependencies/integration: creates the component graph discovered by D71 probing, then establishes supported input/output relationships used later by atomic state builders.
- Risks/study notes: component IDs are positional contracts across generic and D71 code. `komeda_pipeline_get_component_pos` is the routing table that maps logical IDs to structure slots and even cross-pipeline objects like compiz/improc.
