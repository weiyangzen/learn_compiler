# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn314/dcn314_fpu.h

Source group: `group-001406-111b5400b7ed`
Grouped report: `Docs/researches/groups/group-001406-111b5400b7ed_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn314/dcn314_fpu.h`
- Purpose: small platform header for DCN3.14 FPU/DML integration.
- Important symbols: size-policy macros `DCN3_14_DEFAULT_DET_SIZE`, `DCN3_14_MAX_DET_SIZE`, `DCN3_14_MIN_COMPBUF_SIZE_KB`, and `DCN3_14_CRB_SEGMENT_SIZE_KB`; function declarations `dcn314_update_bw_bounding_box_fpu()` and `dcn314_populate_dml_pipes_from_context_fpu()`.
- Dependencies: requires `struct dc`, `struct clk_bw_params`, `struct dc_state`, `display_e2e_pipe_params_st`, and `enum dc_validate_mode` from surrounding DC/DML headers.
- Integration role: provides the externally consumed constants and entry points for the DCN3.14 DML setup path.
- Risks: the DET/compbuf constants are easy to treat as simple tunables, but they are baked into sizing policy in the `.c` file and therefore affect bandwidth validation and request behavior.
- Study notes: use this header as the top-level inventory for DCN3.14-specific DML setup; most substantive behavior is in `dcn314_fpu.c`.
