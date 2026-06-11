# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/aperture_gm.c

Source group: `group-001685-010320ddb8cd`
Grouped report: `Docs/researches/groups/group-001685-010320ddb8cd_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/aperture_gm.c`
- Purpose: allocates and frees per-vGPU GGTT aperture/hidden GM space plus host fence registers, and tracks quota accounting.
- Important symbols/config: `alloc_gm()`, `alloc_vgpu_gm()`, `alloc_vgpu_fence()`, `intel_vgpu_write_fence()`, `intel_vgpu_alloc_resource()`, `intel_vgpu_free_resource()`; low GM uses `PIN_MAPPABLE`, high GM uses `PIN_HIGH`.
- Dependencies/integration: uses GVT resource/accounting fields, GGTT VM insertion under `ggtt->vm.mutex`, runtime PM/MMIO access wrappers, and fence reservation helpers. It is the resource backend for vGPU creation/reset/destruction.
- Risks/study notes: resource checks are based on requested sizes/fence counts before alignment and actual GGTT insertion; fence clear/write paths require wakelock discipline; cleanup order matters because partially allocated low/high GM and fences are freed on different paths.
