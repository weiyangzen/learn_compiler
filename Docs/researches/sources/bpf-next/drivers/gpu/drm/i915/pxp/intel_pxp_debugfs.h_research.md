# Research: sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_debugfs.h

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_debugfs.h`
- Purpose: conditional declaration for PXP debugfs registration.
- Important symbols/config: `intel_pxp_debugfs_register()` real vs stub under `CONFIG_DRM_I915_PXP`.
- Dependencies/integration: keeps non-PXP builds link-clean.
- Risks/study notes: no runtime support check here; callers rely on `intel_pxp_is_supported()` in the implementation.
