# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/display_rq_dlg_helpers.h

Source group: `group-001411-d8c6990abe42`
Grouped report: `Docs/researches/groups/group-001411-d8c6990abe42_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/display_rq_dlg_helpers.h`
- Purpose: header for the debug print helpers used by DML RQ/DLG code.
- Important symbols: declarations for `print__rq_params_st()`, `print__dlg_sys_params_st()`, `print__rq_regs_st()`, `print__dlg_regs_st()`, and `print__ttu_regs_st()`.
- Dependencies: includes `display_mode_lib.h` so all `_vcs_dpi_display_*` struct types are visible.
- Integration role: lightweight debug interface shared by calculator code.
- Risks: minimal by itself; its usefulness depends on the underlying logger macros being enabled.
- Study notes: there is no conditional compilation here, so any gating of debug output happens deeper in the logging path.
