# Research: sources/bpf-next/drivers/gpu/drm/i915/intel_runtime_pm.c

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/intel_runtime_pm.c`
- Purpose: implements i915 device-level runtime PM reference management, wrapping Linux `pm_runtime_*` with i915-specific wakeref accounting, debug tracking, and display-facing adapters.
- Important symbols: `intel_runtime_pm_get*()`/`put*()` variants, `intel_runtime_pm_enable()/disable()`, `intel_runtime_pm_init_early()`, `i915_display_rpm_interface`, and debug-only tracker helpers gated by `CONFIG_DRM_I915_DEBUG_RUNTIME_PM`.
- Dependencies/integration: depends on `pm_runtime`, `drm_WARN*`, `intel_wakeref` tracking, and is the bridge used by display code via `intel_display_rpm_interface`; also initializes `userfault_wakeref` and LMEM userfault list state.
- Risks/study notes: wakeref count packs raw refs and wakelock refs into one atomic with `INTEL_RPM_WAKELOCK_BIAS`; mismatched raw vs checked puts can hide leaks. `intel_runtime_pm_get_noresume()` assumes an existing active/raw ref. `enable()` intentionally disables direct-complete and has special handling for `!rpm->available` and dGPU autosuspend.
