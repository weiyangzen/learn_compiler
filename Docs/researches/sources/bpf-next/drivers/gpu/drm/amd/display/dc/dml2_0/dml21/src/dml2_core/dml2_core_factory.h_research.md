# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_factory.h

Source group: `group-001415-5af079d6ba3a`
Grouped report: `Docs/researches/groups/group-001415-5af079d6ba3a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_factory.h`
- Purpose: tiny declaration header for the core factory.
- Important symbols: `dml2_core_create`.
- Dependencies: includes `dml2_internal_shared_types.h` and `dml_top_types.h` for `enum dml2_project_id` and `struct dml2_core_instance`.
- Integration role: public entry for wiring a per-project core backend.
- Risks/study notes: none in the header itself; behavior is entirely in the `.c`.
