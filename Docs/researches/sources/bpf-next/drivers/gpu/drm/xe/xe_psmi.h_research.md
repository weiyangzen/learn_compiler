# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_psmi.h

Source group: `group-001841-cce9faf8664b`
Grouped report: `Docs/researches/groups/group-001841-cce9faf8664b_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_psmi.h`
- Purpose: PSMI init/debugfs declarations.
- Important symbols: `xe_psmi_init()`, `xe_psmi_debugfs_register()`.
- Dependencies/integration: called from device init/debugfs registration paths.
- Risks/study notes: behavior is gated at runtime by configfs, not by compile-time stubs.
