# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dce120/irq_service_dce120.h

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dce120/irq_service_dce120.h`
- Purpose: minimal declaration header for creating the DCE12 IRQ service.
- Important symbols: `dal_irq_service_dce120_create`.
- Dependencies/integration: includes generic `irq_service.h`.
- Risks/study notes: no translator/helper declarations here because DCE12 leans on DCE11 shared functions from the `.c` side.
