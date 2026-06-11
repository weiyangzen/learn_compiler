# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_mocs.h

Source group: `group-001678-492862c51407`
Grouped report: `Docs/researches/groups/group-001678-492862c51407_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_mocs.h`
- Purpose: documents MOCS rationale and exports initialization entrypoints.
- Important symbols/configuration: `intel_mocs_init()`, `intel_mocs_init_engine()`, `intel_set_mocs_index()`.
- Dependencies/integration: used during GT bring-up and per-engine initialization.
- Risks/study notes: the doc block is useful context: only part of MOCS state is context-saved, so boot/init programming order matters.
