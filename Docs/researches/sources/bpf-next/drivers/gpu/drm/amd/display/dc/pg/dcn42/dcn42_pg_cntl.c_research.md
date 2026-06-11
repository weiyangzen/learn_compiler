# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/pg/dcn42/dcn42_pg_cntl.c

Source group: `group-001439-c1674472b379`
Grouped report: `Docs/researches/groups/group-001439-c1674472b379_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/pg/dcn42/dcn42_pg_cntl.c`
- Purpose: DCN4.2 power-gating controller, expanding DCN3.5 logic with separate memory/DIO domains and DCCG coordination during power transitions.
- Important symbols: `pg_cntl42_*_pg_status/control()` family, `pg_cntl42_mem_pg_control()`, `pg_cntl42_dio_pg_control()`, `pg_cntl42_init_pg_status()`, `pg_cntl42_create()`, `dcn42_pg_cntl_destroy()`, `pg_cntl42_funcs`.
- Dependencies: same base dependencies as DCN3.5 plus `dccg->funcs->enable_dsc/disable_dsc` and `dccg_enable_global_fgcg`.
- Integration role: provides a richer `pg_cntl_funcs` vtable where memory and DIO are first-class domains and DSC/HUBP/HPO power-on can temporarily disable global FGCG.
- Risks/study notes: the code mixes register PG state with software-tracked resource enables; some shutdown paths refuse to gate if software state says dependent resources are already off, which is conservative but can hide bookkeeping bugs; unlike DCN3.5, this file does not expose a printable status helper in its vtable.
