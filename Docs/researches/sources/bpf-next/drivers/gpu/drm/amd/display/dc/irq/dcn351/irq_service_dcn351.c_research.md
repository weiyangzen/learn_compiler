# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c

Source group: `group-001433-b0921a9a6665`
Grouped report: `Docs/researches/groups/group-001433-b0921a9a6665_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c`
- Purpose: DCN3.5.1 IRQ service; same runtime-initialized pattern as DCN3.5, with split init macros wrapped in braces.
- Important symbols: `irq_source_info_dcn351`, `dcn351_irq_init_part_1/2`, `to_dal_irq_source_dcn351`, `BASE_INNER(seg) ctx->dcn_reg_offsets[seg]`.
- Dependencies: generic IRQ service, DCE110 helpers, `dcn_3_5_1_*` headers, DCN source IDs.
- Integration role: fills a mutable IRQ table at construct time, then attaches it to the generic service.
- Risks/study notes: shares the same global mutable-table risk as DCN3.5; the init macros include many dummy placements to preserve enum alignment and should be audited carefully if `irq_types.h` changes.
