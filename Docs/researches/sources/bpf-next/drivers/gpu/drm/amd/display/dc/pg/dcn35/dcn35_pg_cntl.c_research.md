# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/pg/dcn35/dcn35_pg_cntl.c

Source group: `group-001439-c1674472b379`
Grouped report: `Docs/researches/groups/group-001439-c1674472b379_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/pg/dcn35/dcn35_pg_cntl.c`
- Purpose: DCN3.5 power-gating controller for DSC, HUBP/DPP, HPO, IO-clock, plane/OTG aggregate, and software state tracking.
- Important symbols: `pg_cntl35_*_pg_status/control()` family, `pg_cntl35_init_pg_status()`, `pg_cntl35_print_pg_status()`, `pg_cntl35_create()`, `dcn_pg_cntl_destroy()`, `pg_cntl35_funcs`.
- Dependencies: `reg_helper.h`, `core_types.h`, `dccg.h`, `dc->debug` flags, `dc->idle_optimizations_allowed`, and `current_state->res_ctx.pipe_ctx`.
- Integration role: implements the `pg_cntl_funcs` vtable used by display power management; tracks resource state in `pg_res_enable` and `pg_pipe_res_enable`.
- Risks/study notes: many operations are suppressed by debug flags and idle-optimization mode; aggregated `plane_otg_pg_control()` depends on software bookkeeping plus current stream presence, so call ordering matters; several routines set `DC_IP_REQUEST_CNTL.IP_REQUEST_EN` but never restore the original value.
