# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn401/dcn401_optc.c

Source group: `group-001439-c1674472b379`
Grouped report: `Docs/researches/groups/group-001439-c1674472b379_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn401/dcn401_optc.c`
- Purpose: DCN4.01 OPTC implementation with more explicit ODM shared-memory allocation, FAMS/FAMS2-aware DRR control, custom global-sync programming, and update-lock helpers.
- Important symbols: `decide_odm_mem_bit_map()`, `optc401_set_odm_combine()`, `optc401_set_drr()`, `optc401_set_vtotal_min_max()`, `optc401_program_global_sync()`, `optc401_set_vupdate_keepout()`, `optc401_wait_update_lock_status()`, `dcn401_tg_funcs`.
- Dependencies: adds `dc_dmub_srv.h`; heavily depends on `dc->caps.dmub_caps.fams_ver`, `dc->debug.fams_version`, and `dc->debug.fams2_config`.
- Integration role: is the first visible generation where ODM combine supports 3:1 explicitly and where DRR/min-max updates may bypass register writes entirely in favor of DMUB FAMS/FAMS2 commands.
- Risks/study notes: the shared-memory allocator comment says software must avoid double allocation across OPTCs, but the visible function only computes this OPTC’s bitmap; `program_global_sync()` hard-breaks on `vstartup_start == 0`; the 3:1 ODM path uses `OPTC_WIDTH_CONTROL2` and forces `H_TIMING_DIV_BY4`, which is subtle but important.
