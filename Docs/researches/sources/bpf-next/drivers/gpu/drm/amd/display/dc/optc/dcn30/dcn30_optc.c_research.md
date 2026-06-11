# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn30/dcn30_optc.c

Source group: `group-001438-808a52c61547`
Grouped report: `Docs/researches/groups/group-001438-808a52c61547_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn30/dcn30_optc.c`
- Purpose: DCN3.0 OPTC implementation adding new lock-window programming, output muxing, extended blank-color precision, 4-way ODM combine, DRR trigger windows/change limits, DMUB-assisted VTotal updates, and update-pending introspection.
- Important symbols: `optc3_triplebuffer_lock`, `optc3_lock_doublebuffer_enable/disable`, `optc3_lock`, `optc3_set_out_mux`, `optc3_program_blank_color`, `optc3_set_drr_trigger_window`, `optc3_set_vtotal_change_limit`, `optc3_set_dsc_config`, `optc3_set_odm_bypass`, `optc3_set_odm_combine`, `optc3_get_optc_double_buffer_pending`, `optc3_get_otg_update_pending`, `optc3_get_pipe_update_pending`, `optc3_set_vtotal_min_max`, `optc3_tg_init`; vtable `dcn30_tg_funcs`.
- Dependencies: uses DMUB service `dc_dmub_srv_drr_update_cmd`, DC caps/debug flags, math helpers, and inherits many DCN10/DCN20 routines.
- Integration role: this is the generation where OPTC becomes more tightly integrated with firmware-assisted DRR and wider ODM topologies, while also surfacing more status for synchronization and debugging.
- Risks: lock-window programming depends on runtime blanking counts and `opp_count`, so topology mistakes can misalign updates. `set_vtotal_min_max` bifurcates behavior based on DMUB capabilities and `disable_fams`, which complicates debugging. ODM memory-mask calculation is manual and topology-sensitive.
- Study notes: compare with DCN20 to see the migration from `*_DIV_BY2` fields to more general `OTG_H_TIMING_DIV_MODE` and from simple locks to programmable DB windows.
