# Research: sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_pm.h

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_pm.h`
- Purpose: PM hook declarations with non-PXP stubs.
- Important symbols/config: suspend/runtime suspend/resume entry points gated by `CONFIG_DRM_I915_PXP`.
- Dependencies/integration: used from broader i915 PM orchestration.
- Risks/study notes: behavior is entirely compiled out for non-PXP builds.
