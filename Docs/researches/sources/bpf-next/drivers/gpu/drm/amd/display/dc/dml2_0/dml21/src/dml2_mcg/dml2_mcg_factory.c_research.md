# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_mcg/dml2_mcg_factory.c

Source group: `group-001415-5af079d6ba3a`
Grouped report: `Docs/researches/groups/group-001415-5af079d6ba3a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_mcg/dml2_mcg_factory.c`
- Purpose: project-ID based constructor for MCG instances.
- Important symbols: `dml2_mcg_create`, `dummy_build_min_clock_table`.
- Dependencies: binds to `mcg_dcn4_build_min_clock_table` and `mcg_dcn42_build_min_clock_table`.
- Integration role: selects the proper minimum-clock generator for stage1/DCN4/DCN42.
- Risks/study notes: stage1 again uses a dummy success path, so callers must treat early-stage data carefully.
