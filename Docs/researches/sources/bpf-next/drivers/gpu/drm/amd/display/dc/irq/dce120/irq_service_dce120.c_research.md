# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dce120/irq_service_dce120.c

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dce120/irq_service_dce120.c`
- Purpose: DCE12 IRQ-service implementation using SoC15-style base/offset macros while reusing DCE11 source translation and vblank helper behavior.
- Important symbols: `IRQ_REG_ENTRY`, macro-generated `irq_source_info_dce120[]`, `irq_service_funcs_dce120`, constructor/create.
- Dependencies/integration: includes DCE12 offset/mask headers, SoC15/Vega10 IP offsets, and reuses `dce110_vblank_set` plus `to_dal_irq_source_dce110`.
- Risks/study notes: most logic is table construction, so correctness depends on register macro definitions; reuse of DCE11 translator implies identical interrupt source numbering semantics across these generations.
