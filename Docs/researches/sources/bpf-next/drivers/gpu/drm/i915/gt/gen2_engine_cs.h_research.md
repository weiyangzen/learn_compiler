# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/gen2_engine_cs.h

Source group: `group-001674-e2fbda1bba57`
Grouped report: `Docs/researches/groups/group-001674-e2fbda1bba57_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/gen2_engine_cs.h`
Purpose: declarations for gen2/gen4/gen5 engine command-streamer helpers.
Key symbols: flush, breadcrumb, batch-start, and IRQ enable/disable prototypes.
Dependencies/integration: included by engine initialization code needing generation-specific function tables.
Risks/study notes: header reflects the public surface of the older-engine backend in this subset.
