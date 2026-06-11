# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn20/irq_service_dcn20.h

Source group: `group-001433-b0921a9a6665`
Grouped report: `Docs/researches/groups/group-001433-b0921a9a6665_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn20/irq_service_dcn20.h`
- Purpose: minimal constructor declaration for the DCN2.0 IRQ service.
- Important symbols: `dal_irq_service_dcn20_create`.
- Dependencies: includes shared `../irq_service.h` for `struct irq_service` and init types.
- Integration role: public per-IP entry point consumed by display resource creation code.
- Risks/study notes: no version-specific data here; all behavior lives in the `.c` file.
