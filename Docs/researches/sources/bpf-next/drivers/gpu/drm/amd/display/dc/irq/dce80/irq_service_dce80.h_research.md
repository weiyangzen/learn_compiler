# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dce80/irq_service_dce80.h

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dce80/irq_service_dce80.h`
- Purpose: minimal create declaration for DCE8 IRQ service.
- Important symbols: `dal_irq_service_dce80_create`.
- Dependencies/integration: includes generic `irq_service.h`.
- Risks/study notes: translation/helper reuse is implicit through the `.c` file, not the header API.
