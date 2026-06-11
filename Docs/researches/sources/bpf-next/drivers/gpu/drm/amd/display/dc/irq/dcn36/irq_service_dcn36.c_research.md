# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn36/irq_service_dcn36.c

Source group: `group-001433-b0921a9a6665`
Grouped report: `Docs/researches/groups/group-001433-b0921a9a6665_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn36/irq_service_dcn36.c`
- Purpose: DCN3.6 IRQ service; structurally another runtime-built table variant for four active display pipes plus DMUB outbox.
- Important symbols: `irq_source_info_dcn36`, `dcn36_irq_init_part_1/2`, `to_dal_irq_source_dcn36`, mutable `irq_service_funcs_dcn36`.
- Dependencies: generic IRQ code, DCE110 helpers, `dcn_3_6_0_*` headers, context-derived register base offsets.
- Integration role: constructor computes the per-source table using `ctx->dcn_reg_offsets`, then generic service methods consume it.
- Risks/study notes: same shared mutable-table concern as DCN3.5/3.5.1; copyright and SPDX indicate this is the newest visible generation, so it is a useful reference for current table shape.
