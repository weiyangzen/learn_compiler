# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn32/irq_service_dcn32.c

Source group: `group-001433-b0921a9a6665`
Grouped report: `Docs/researches/groups/group-001433-b0921a9a6665_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn32/irq_service_dcn32.c`
- Purpose: DCN3.2 IRQ service, notable for exposing VLINE1 and VLINE2 interrupt registers in addition to VLINE0.
- Important symbols: `vline1_int_entry`, `vline2_int_entry`, `irq_source_info_dcn32`, `to_dal_irq_source_dcn32`.
- Dependencies: generic IRQ layer, DCE110 helper layer, `dcn_3_2_0_*` headers, source IDs.
- Integration role: extends the standard per-source table so higher layers can use multiple programmable line interrupts per timing generator where present.
- Risks/study notes: decode switch only maps VLINE0 sources; VLINE1/VLINE2 exist only as programmable table entries, not as decoded hardware interrupt IDs here. Table ordering near DMUB/VUPDATE/VLINE blocks differs from earlier generations but still relies on exact enum positions.
