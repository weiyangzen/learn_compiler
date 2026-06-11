# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq_types.h

Source group: `group-001433-b0921a9a6665`
Grouped report: `Docs/researches/groups/group-001433-b0921a9a6665_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq_types.h`
- Purpose: central ABI-like enum definitions for all display IRQ sources and related interrupt parameter types.
- Important symbols: `enum dc_irq_source`, `DAL_IRQ_SOURCES_NUMBER`, `enum irq_type`, `struct dc_interrupt_params`, `DAL_VALID_IRQ_SRC_NUM`.
- Dependencies: `os_types.h`; forward declares `struct dc_context`.
- Integration role: all IRQ tables rely on exact enum ordering, and comments explicitly state that order must match the base driver; later source tables use these enum values as direct array indices.
- Risks/study notes: this is the most coupling-sensitive file in the subset. Adding/reordering entries without updating every generation table and any base-driver expectations would silently corrupt interrupt mapping.
