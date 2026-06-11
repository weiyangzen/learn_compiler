# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_pm.h

Source group: `group-001841-cce9faf8664b`
Grouped report: `Docs/researches/groups/group-001841-cce9faf8664b_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pm.h`
- Purpose: PM API surface plus scope-guard helpers for runtime PM references.
- Important symbols: runtime PM accessors, `DEFAULT_VRAM_THRESHOLD`, `DEFINE_GUARD(...)` macros for scoped wakeref handling.
- Dependencies/integration: widely included by ioctl, debugfs, exec, and probe/remove code.
- Risks/study notes: the guard macros encode intended usage style; mixing manual get/put with guard-based ownership requires care.
