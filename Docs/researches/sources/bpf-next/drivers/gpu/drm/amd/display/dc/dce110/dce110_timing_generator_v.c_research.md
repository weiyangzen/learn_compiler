# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_timing_generator_v.c

Source group: `group-001393-af8aff7eac18`
Grouped report: `Docs/researches/groups/group-001393-af8aff7eac18_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_timing_generator_v.c`
- Purpose: DCE11 underlay timing-generator variant using `CRTCV*` registers rather than primary `CRTC*` registers.
- Important symbols: `dce110_timing_generator_v_enable_crtc`, `_program_blanking`, `_enable_advanced_request`, `_set_blank`, `_set_colors`, and `dce110_tg_v_funcs`.
- Dependencies: shared DCE11 TG header plus underlay-specific header `dce110_timing_generator_v.h`; DCE11 `CRTCV` register definitions; logger macros for unsupported paths.
- Integration role: provides a reduced-capability timing generator for `CONTROLLER_ID_UNDERLAY0`.
- Risks: many features are absent or explicitly unsupported (`get_position = NULL`, timing sync/GSL/reset trigger log errors, no VGA handling); one write in enable path targets `mmCRTCV_MASTER_UPDATE_MODE` twice, likely intended to touch a different register.
- Study notes: reuses generic validation from `dce110_tg_validate_timing`; underlay still supports blanking, colors, frame counting, and advanced request programming.
