# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn315/irq_service_dcn315.c

Source group: `group-001433-b0921a9a6665`
Grouped report: `Docs/researches/groups/group-001433-b0921a9a6665_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn315/irq_service_dcn315.c`
- Purpose: DCN3.1.5 IRQ service with more locally defined base segments than earlier 3.1 variants.
- Important symbols: local `DCN_BASE__INST0_SEG[0-5]`, `to_dal_irq_source_dcn315`, `irq_source_info_dcn315`, DMUB/HPD/VBLANK/VUPDATE/VLINE0 macros.
- Dependencies: generic IRQ layer, DCE110 helper layer, `dcn_3_1_5_*` headers, DCN source ID header.
- Integration role: static table-backed interrupt service for a 4-display active configuration plus DMUB outbox.
- Risks/study notes: hardcoded segment constants are a portability hazard; despite decode support for six VBLANK/VUPDATE/VLINE0 instances, only four are present in the table.
