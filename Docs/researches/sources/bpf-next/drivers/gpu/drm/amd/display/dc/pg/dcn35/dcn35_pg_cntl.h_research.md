# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/pg/dcn35/dcn35_pg_cntl.h

Source group: `group-001439-c1674472b379`
Grouped report: `Docs/researches/groups/group-001439-c1674472b379_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/pg/dcn35/dcn35_pg_cntl.h`
- Purpose: register definitions, field macros, structs, and prototypes for the DCN3.5 PG controller.
- Important symbols: `PG_CNTL_REG_LIST_DCN35()`, `PG_CNTL_MASK_SH_LIST_DCN35(mask_sh)`, `struct pg_cntl_shift`, `struct pg_cntl_mask`, `struct pg_cntl_registers`, `struct dcn_pg_cntl`, `pg_cntl35_create()`.
- Dependencies: includes `pg_cntl.h` and relies on `SR` plus custom `PG_CNTL_SF()` macro expansion.
- Integration role: defines the hardware-description tables consumed by `dcn35_pg_cntl.c` and the concrete wrapper struct used with `container_of`.
- Risks/study notes: the resource enums tracked in the `.c` file are not defined here, so understanding full state semantics requires pairing this header with `pg_cntl.h`; the header also declares `dcn_pg_cntl_destroy()`, which is shared by DCN3.5 code.
