# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn35/irq_service_dcn35.c

Source group: `group-001433-b0921a9a6665`
Grouped report: `Docs/researches/groups/group-001433-b0921a9a6665_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn35/irq_service_dcn35.c`
- Purpose: DCN3.5 IRQ service that moves from a fully static designated initializer to runtime table population using `ctx->dcn_reg_offsets`.
- Important symbols: `BASE_INNER(seg) ctx->dcn_reg_offsets[seg]`, mutable `irq_source_info_dcn35`, `dcn35_irq_init_part_1/2`, `REG_STRUCT`.
- Dependencies: generic IRQ code, DCE110 helpers, `dcn_3_5_0_*` headers, `struct dc_context` from init data.
- Integration role: during `dcn35_irq_construct`, macros fill the global table with computed register addresses before wiring it into `irq_service`.
- Risks/study notes: runtime initialization makes the table context-sensitive and mutable; because `irq_source_info_dcn35` is file-static shared storage, concurrent construction for different contexts would overwrite entries. This is a key behavioral difference from earlier `const` tables.
