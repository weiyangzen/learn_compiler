# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/pg/dcn42/dcn42_pg_cntl.h

Source group: `group-001439-c1674472b379`
Grouped report: `Docs/researches/groups/group-001439-c1674472b379_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/pg/dcn42/dcn42_pg_cntl.h`
- Purpose: DCN4.2 PG controller register/field schema and public prototypes.
- Important symbols: `PG_CNTL_REG_LIST_DCN42()`, `PG_CNTL_MASK_SH_LIST_DCN42(mask_sh)`, `struct pg_cntl_shift`, `struct pg_cntl_mask`, `struct pg_cntl_registers`, `pg_cntl42_create()`, `pg_cntl42_mem_pg_control()`, `pg_cntl42_dio_pg_control()`.
- Dependencies: includes `pg_cntl.h`; extends the DCN3.5 domain set with `DOMAIN26_*`.
- Integration role: supplies the register map used by `dcn42_pg_cntl.c` and exposes the extra memory/DIO control entry points.
- Risks/study notes: unlike the DCN3.5 header, the shift/mask structs are minimal and do not carry the extra `IPS*` placeholders; any shared initialization code must match this reduced layout exactly.
