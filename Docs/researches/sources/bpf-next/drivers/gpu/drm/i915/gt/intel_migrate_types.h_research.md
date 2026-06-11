# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_migrate_types.h

Source group: `group-001678-492862c51407`
Grouped report: `Docs/researches/groups/group-001678-492862c51407_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_migrate_types.h`
- Purpose: stores migration service state.
- Important symbols/configuration: `struct intel_migrate { struct intel_context *context; }`.
- Dependencies/integration: the single pinned template context is reused to clone per-operation contexts.
- Risks/study notes: state is intentionally tiny; behavior complexity lives in `intel_migrate.c`.
