# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_factory.c

Source group: `group-001415-5af079d6ba3a`
Grouped report: `Docs/researches/groups/group-001415-5af079d6ba3a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_factory.c`
- Purpose: project-ID based constructor for `dml2_core_instance`.
- Important symbols: `dml2_core_create`, `core_dcn4_initialize`, `core_dcn4_mode_support`, `core_dcn4_mode_programming`, `core_dcn42_initialize`.
- Dependencies: pulls implementation entry points from `dml2_core_dcn4.h` and zeroes the instance with `memset`.
- Integration role: central dispatch point that binds the generic core interface to DCN4/DCN42 implementations. `dml2_project_dcn4x_stage1` is explicitly unsupported here.
- Risks/study notes: stage2/stage2_auto_drr_svp reuse the same DCN4 function table; only DCN42 swaps `initialize`. Unsupported/invalid projects silently return `false`.
