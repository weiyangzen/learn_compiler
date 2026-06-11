# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dce60/irq_service_dce60.h

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dce60/irq_service_dce60.h`
- Purpose: declarations for DCE6 IRQ service creation and source translation.
- Important symbols: `to_dal_irq_source_dce60` and `dal_irq_service_dce60_create`.
- Dependencies/integration: includes generic `irq_service.h`.
- Risks/study notes: unlike some other per-generation headers, this one exposes its translator because it is not shared from DCE11.
