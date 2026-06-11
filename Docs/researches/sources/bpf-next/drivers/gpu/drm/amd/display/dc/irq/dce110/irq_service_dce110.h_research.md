# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dce110/irq_service_dce110.h

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dce110/irq_service_dce110.h`
- Purpose: public declarations for the DCE11 IRQ service implementation and shared helper functions reused by other generations.
- Important symbols: create function, `to_dal_irq_source_dce110`, dummy set/ack helpers, and `dce110_vblank_set`.
- Dependencies/integration: includes the generic `irq_service.h`; later DCE/DCN variants reuse these helpers rather than redefining them.
- Risks/study notes: this header is more than a local declaration file because it exports shared utility entry points used cross-generation.
