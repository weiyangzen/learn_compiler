# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c

Source group: `group-001433-b0921a9a6665`
Grouped report: `Docs/researches/groups/group-001433-b0921a9a6665_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c`
- Purpose: DCN4.1 IRQ service with static `const` table again and support for VLINE0/1/2 plus DMUB outbox.
- Important symbols: `to_dal_irq_source_dcn401`, `irq_source_info_dcn401`, `vline1_int_entry`, `vline2_int_entry`.
- Dependencies: generic IRQ layer, DCE110 helpers, `dcn_4_1_0_*` headers, local `DCN_BASE__INST0_SEG2`.
- Integration role: supplies compile-time register metadata and source decoding for the DCN4.1 generation.
- Risks/study notes: table only backs four HPD and four PFLIP instances despite decoder cases for six; unlike 3.5+ runtime variants, this returns to immutable static table construction.
