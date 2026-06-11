# Research: sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_plane.c

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_plane.c`
- Purpose: DRM plane implementation and plane-to-layer data-flow admission.
- Important symbols/configuration: `komeda_plane_init_data_flow`, `komeda_plane_atomic_check`, `komeda_plane_format_mod_supported`, `komeda_plane_add`, `komeda_kms_add_planes`.
- Dependencies/integration: converts DRM plane state into `komeda_data_flow_cfg`, then calls generic layer/split builders in `komeda_pipeline_state.c`; advertises formats/modifiers from the device format table.
- Risks/study notes: z-order handling depends on prior normalization in KMS code. Rotation is simplified against format caps, so visible user rotation support is narrower than generic DRM unless the chip table permits it.
