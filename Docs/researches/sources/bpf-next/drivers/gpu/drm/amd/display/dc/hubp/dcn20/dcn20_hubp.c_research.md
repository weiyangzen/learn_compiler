# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn20/dcn20_hubp.c

Source group: `group-001424-2f8fc7a53c29`
Grouped report: `Docs/researches/groups/group-001424-2f8fc7a53c29_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn20/dcn20_hubp.c`
- Purpose: DCN2.0 HUBP specialization extending DCN1.0 with updated VM aperture programming, DMData support, triple buffering/GSL controls, cursor offload-aware state caching, and DML validation logging.
- Important symbols: `hubp2_set_vm_system_aperture_settings`, `hubp2_setup[_interdependent]`, `hubp2_program_surface_flip_and_addr`, `hubp2_enable_triplebuffer`, `hubp2_dmdata_*`, `hubp2_cursor_set_*`, `hubp2_validate_dml_output`, and `dcn20_hubp_funcs`.
- Dependencies/integration: reuses DCN1 helpers (`hubp1_*`, `min_set_viewport`) while switching to `dcn_hubp2_registers`/masks/shifts from the DCN2 header. It also depends on the logging path via `DC_LOG_DEBUG` for runtime comparison of programmed vs expected DML outputs.
- Risks/study notes: DCN2 changes semantics in a few non-obvious places: VM aperture low/high now use packed `[48:18]` registers, `set_blank_regs` forces `HUBP_TTU_DISABLE=0`, cursor programming is skipped when `cursor_offload` is enabled, and validation code is verbose but observational only.
