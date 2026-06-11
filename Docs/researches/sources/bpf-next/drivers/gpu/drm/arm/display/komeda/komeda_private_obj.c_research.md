# Research: sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_private_obj.c

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_private_obj.c`
- Purpose: defines DRM private-object state lifecycle for every Komeda component type and for whole pipelines.
- Important symbols/configuration: per-type `atomic_create_state`, `atomic_duplicate_state`, `atomic_destroy_state`; `komeda_component_state_reset`; `komeda_kms_add_private_objs`; `komeda_kms_cleanup_private_objs`.
- Dependencies/integration: underpins the atomic state model used by `komeda_pipeline_state.c`; every component and pipeline is tracked as a DRM private object.
- Risks/study notes: duplicate-state handlers intentionally reset binding/input-activity fields while copying configuration payload, which is subtle but necessary for recomputing claims on each atomic check. This file explains why state reconstruction works without stale resource ownership leaking across commits.
