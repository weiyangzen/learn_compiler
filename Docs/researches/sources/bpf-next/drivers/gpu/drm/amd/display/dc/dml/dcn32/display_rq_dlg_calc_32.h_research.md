# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn32/display_rq_dlg_calc_32.h

Source group: `group-001410-c1c650839c68`
Grouped report: `Docs/researches/groups/group-001410-c1c650839c68_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn32/display_rq_dlg_calc_32.h`
Header for the DCN32 RQ/DLG calculator, exporting the two v2-style entry points that consume compacted `display_e2e_pipe_params_st` arrays and populate register structs. It depends on `display_rq_dlg_helpers.h` and forward-declares `struct display_mode_lib`, making it the bridge used by `display_mode_lib.c` dispatch. Main study note is that DCN32 changed the API shape versus earlier generations; callers must use the v2 slots, and the stale comments referencing older names/parameters are a maintenance risk.
