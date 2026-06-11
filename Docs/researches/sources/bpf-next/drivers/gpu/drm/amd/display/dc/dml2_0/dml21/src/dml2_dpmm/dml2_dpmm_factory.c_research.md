# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_dpmm/dml2_dpmm_factory.c

Source group: `group-001415-5af079d6ba3a`
Grouped report: `Docs/researches/groups/group-001415-5af079d6ba3a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_dpmm/dml2_dpmm_factory.c`
- Purpose: project-ID based constructor for DPMM instances.
- Important symbols: `dml2_dpmm_create`, `dummy_map_mode_to_soc_dpm`, `dummy_map_watermarks`.
- Dependencies: binds to `dml2_dpmm_dcn4.h` implementations and uses `memset`.
- Integration role: chooses between no-op stage1 behavior, DCN3-style DPM mapping for some DCN4 projects, and DCN4/DCN42-specific watermark mapping.
- Risks/study notes: stage1 intentionally returns success with dummy handlers, so upstream must know that results are placeholders. `dml2_project_dcn4x_stage2` still uses dummy watermark mapping.
