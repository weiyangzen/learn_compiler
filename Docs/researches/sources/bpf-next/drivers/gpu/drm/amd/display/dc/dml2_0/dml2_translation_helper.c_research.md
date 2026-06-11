# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_translation_helper.c

Source group: `group-001417-82563c466081`
Grouped report: `Docs/researches/groups/group-001417-82563c466081_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_translation_helper.c`
- Purpose: translates DC driver objects into DML2 input structures and also initializes native hardcoded IP/SOC/state tables for multiple DCN projects.
- Important symbols: `dml2_init_ip_params`, `dml2_init_socbb_params`, `dml2_init_soc_states`, `dml2_translate_ip_params`, `dml2_translate_socbb_params`, `dml2_translate_soc_states`, `map_dc_state_into_dml_display_cfg`, and `dml2_update_pipe_ctx_dchub_regs`.
- Dependencies: depends on `display_mode_core.h`, DC stream/plane/pipe structures, scaling helpers like `resource_build_scaling_params`, project IDs, and the scratch mapping tables inside `dml2_context`.
- Integration role: this is the core adapter between the kernel DC state model and the DML display configuration model; nearly every validation/programming path passes through it.
- Risks: many project constants are hardcoded; there are duplicated helper concepts (`get_plane_id` also exists elsewhere), mapping uses scratch validity bits extensively, and several field assignments are policy-laden rather than purely translational.
- Study notes: the file has two distinct responsibilities: native table construction for “use native SOC BB construction” mode, and object-by-object DC→DML translation for runtime validation.
