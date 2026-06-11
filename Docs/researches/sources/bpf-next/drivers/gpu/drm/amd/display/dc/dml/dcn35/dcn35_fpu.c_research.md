# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn35/dcn35_fpu.c

Source group: `group-001410-c1c650839c68`
Grouped report: `Docs/researches/groups/group-001410-c1c650839c68_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn35/dcn35_fpu.c`
DCN3.5’s FPU layer defines updated IP/SOC defaults, maps runtime clock tables into DML states in `dcn35_update_bw_bounding_box_fpu()`, customizes pipe inputs in `dcn35_populate_dml_pipes_from_context_fpu()`, and decides z-state support in `dcn35_decide_zstate_support()`. Important symbols are `dcn3_5_ip`, `dcn3_5_soc`, the `micro_sec_to_vert_lines()` and back-porch helpers, per-pipe overrides such as forced `immediate_flip`, `vblank_nom` clamping, DSC input BPC derivation, DET-size heuristics, and eDP ODM boot optimization. It integrates DML with live `dc_state`/`pipe_ctx` objects and link power features; main risks are the unimplemented `dcn35_build_wm_range_table_fpu()`, max-clock collapsing across all voltage states, and several hardcoded heuristics that can change underflow/z-state behavior without localized validation.
