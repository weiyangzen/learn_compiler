# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_migrate.h

Source group: `group-001678-492862c51407`
Grouped report: `Docs/researches/groups/group-001678-492862c51407_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_migrate.h`
- Purpose: declares migration context creation plus copy/clear APIs for both shared `intel_migrate` and explicit `intel_context` callers.
- Important symbols/configuration: `intel_migrate_init()`, `intel_migrate_create_context()`, `intel_migrate_copy()`, `intel_context_migrate_copy()`, `intel_migrate_clear()`, `intel_context_migrate_clear()`, `intel_migrate_fini()`.
- Dependencies/integration: references GEM ww contexts, dependencies, requests, GT, and scatterlists.
- Risks/study notes: split API exposes both high-level service use and lower-level “already pinned context” use; caller must choose the right ownership model.
