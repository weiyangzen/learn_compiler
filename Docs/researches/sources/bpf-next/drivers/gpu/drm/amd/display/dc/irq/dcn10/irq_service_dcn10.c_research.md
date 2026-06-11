# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn10/irq_service_dcn10.c

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn10/irq_service_dcn10.c`
- Purpose: DCN1 IRQ-service implementation with DCN-specific source translation and register tables for HPD, HUBP flip, OTG vstartup/vline/vupdate interrupts.
- Important symbols: `to_dal_irq_source_dcn10`, `IRQ_REG_ENTRY`, `irq_source_info_dcn10[]`, and constructor/create routines.
- Dependencies/integration: includes DCN1 offset/mask headers, SoC15/Vega10 base offsets, IRQ source ID headers, and reuses DCE11 dummy helpers only.
- Risks/study notes: DCN semantic mapping differs from DCE: VBLANK is sourced from OTG `VSTARTUP`, PFLIP comes from HUBP requestor interrupts, and `VUPDATE` maps to “no lock” events; those differences matter for anyone comparing interrupt behavior across generations.
