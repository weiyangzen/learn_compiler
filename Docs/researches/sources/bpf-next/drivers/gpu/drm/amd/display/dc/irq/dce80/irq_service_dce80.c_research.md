# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dce80/irq_service_dce80.c

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dce80/irq_service_dce80.c`
- Purpose: DCE8 IRQ-service implementation, structurally close to DCE11 but using older DCE8 register headers and DCE-style HPD register naming.
- Important symbols: macro-generated `irq_source_info_dce80[]`, reuse of `dce110_vblank_set`, DCE11 dummy helpers, constructor/create.
- Dependencies/integration: includes DCE8 register headers and Vislands IV source IDs; `irq_service_funcs_dce80` reuses `to_dal_irq_source_dce110`.
- Risks/study notes: like DCE12, most risk is in correct table wiring; sharing DCE11 source translation means interrupt source IDs must remain compatible.
