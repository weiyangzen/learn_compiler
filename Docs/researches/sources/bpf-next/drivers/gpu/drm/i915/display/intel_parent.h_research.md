# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_parent.h

Source group: `group-001664-929da7cfa910`
Grouped report: `Docs/researches/groups/group-001664-929da7cfa910_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_parent.h`
- Purpose: declarations for the parent-wrapper façade.
- Important symbols: one exported wrapper per parent-interface operation, grouped by subsystem.
- Dependencies/integration: included wherever display code needs parent services without direct parent-struct knowledge.
- Risks/study notes: header reveals subsystem partitioning of the parent interface and is a good map for backend ownership boundaries.
