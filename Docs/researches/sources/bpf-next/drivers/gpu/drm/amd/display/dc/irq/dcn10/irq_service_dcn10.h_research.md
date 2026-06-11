# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn10/irq_service_dcn10.h

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn10/irq_service_dcn10.h`
- Purpose: minimal declaration header for DCN1 IRQ service creation.
- Important symbols: `dal_irq_service_dcn10_create`.
- Dependencies/integration: includes generic `irq_service.h`.
- Risks/study notes: all translation specifics stay private to the implementation; callers only see the factory entry point.
