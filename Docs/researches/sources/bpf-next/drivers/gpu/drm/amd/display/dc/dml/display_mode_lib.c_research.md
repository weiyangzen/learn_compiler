# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/display_mode_lib.c

Source group: `group-001410-c1c650839c68`
Grouped report: `Docs/researches/groups/group-001410-c1c650839c68_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/display_mode_lib.c`
Core dispatcher for the DML library: it binds per-generation function tables in `dml_init_instance()`, exposes a status-string helper, and provides verbose logging of pipe inputs and validation results. The main integration point is `struct dml_funcs`; DCN32 is special because only the v2 RQ/DLG callbacks are populated, while older projects use legacy callback signatures. Risks include incomplete `dml_get_status_message()` coverage for newer failure enums, an unhandled default project path that can leave function pointers unset, and `dml_log_mode_support_params()` iterating from `num_states` down to `0`, which looks like an off-by-one read if `num_states` is a count.
