# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/irq_service.h

Source group: `group-001433-b0921a9a6665`
Grouped report: `Docs/researches/groups/group-001433-b0921a9a6665_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/irq_service.h`
- Purpose: internal IRQ service data model and helper prototypes.
- Important symbols: `struct irq_source_info_funcs`, `struct irq_source_info`, `struct irq_service_funcs`, `struct irq_service`, plus prototypes for generic set/ack and HPD helpers.
- Dependencies: public interface header and `irq_types.h`.
- Integration role: the contract between generic code and generation-specific table builders; every backend fills `irq_source_info` records matching this layout.
- Risks/study notes: `src_id`/`ext_id` fields exist in `struct irq_source_info` but are unused in the visible generation tables, so current lookup is enum-indexed, not source-id-driven.
