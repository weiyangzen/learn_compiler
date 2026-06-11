# Research: sources/bpf-next/drivers/gpu/drm/i915/intel_runtime_pm.h

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/intel_runtime_pm.h`
- Purpose: declares `struct intel_runtime_pm`, inline assertions/helpers, and the public runtime-PM API used across i915.
- Important symbols/config: `wakeref_count` bit layout (`INTEL_RPM_WAKELOCK_SHIFT`, `INTEL_RPM_WAKELOCK_BIAS`), assert helpers, `disable_rpm_wakeref_asserts()/enable_rpm_wakeref_asserts()`, and `with_intel_runtime_pm*` loop macros.
- Dependencies/integration: depends on `intel_wakeref.h`, Linux `pm_runtime`, optional debug tracker state under `CONFIG_DRM_I915_DEBUG_RUNTIME_PM`, and exports `i915_display_rpm_interface`.
- Risks/study notes: assert-disabling mutates the same shared packed counter used for real refs, so symmetry matters. LMEM userfault comments document a lock ordering rule: runtime PM first, then `lmem_userfault_lock`.
