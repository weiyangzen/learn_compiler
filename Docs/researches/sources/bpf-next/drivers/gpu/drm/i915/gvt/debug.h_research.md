# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/debug.h

Source group: `group-001685-010320ddb8cd`
Grouped report: `Docs/researches/groups/group-001685-010320ddb8cd_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/debug.h`
- Purpose: centralizes GVT logging macros.
- Important symbols/config: `gvt_err`, `gvt_vgpu_err`, and subsystem-scoped debug macros like `gvt_dbg_mmio`, `gvt_dbg_cmd`, `gvt_dbg_sched`.
- Dependencies/integration: wraps kernel `pr_err`/`pr_debug`; `gvt_vgpu_err` assumes a local `vgpu` pointer name in scope.
- Risks/study notes: macro style is simple but context-dependent; the `vgpu` identifier capture is convenient and fragile if reused outside expected call sites.
