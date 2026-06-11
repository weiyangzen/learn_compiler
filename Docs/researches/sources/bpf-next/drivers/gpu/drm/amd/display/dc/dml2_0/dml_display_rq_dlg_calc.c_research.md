# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml_display_rq_dlg_calc.c

Source group: `group-001417-82563c466081`
Grouped report: `Docs/researches/groups/group-001417-82563c466081_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml_display_rq_dlg_calc.c`
- Purpose: converts programmed DML results into hardware register payloads for request queueing (RQ), display logic generator (DLG), and time-to-use (TTU) blocks.
- Important symbols: `dml_rq_dlg_get_rq_reg`, `dml_rq_dlg_get_dlg_reg`, `dml_rq_dlg_get_arb_params`, plus `is_dual_plane`.
- Dependencies: depends on `display_mode_core` getters for virtually all computed values, uses DML enums for format/swizzle/ODM, and expects mode programming to have already populated cache state.
- Integration role: this is the last-mile register synthesis step used by `dml2_calculate_rq_and_dlg_params` before writing values into `pipe_ctx`.
- Risks: many magic constants and bit-width assumptions are embedded; some fields are clamped while others only `ASSERT`, so release behavior may differ from debug expectations.
- Study notes: RQ/DLG math is very register-format aware; when debugging output mismatches, check unit conversions (`MHz`, `us`, fixed-point shifts) first.
