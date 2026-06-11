# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_sysfs_pm.c

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_sysfs_pm.c`
- Purpose: implements GT sysfs PM, RC6, RPS, throttle-reason, SLPC, media-ratio, and default-value attributes for both legacy device-level and modern `gtN/` layouts.
- Important symbols: large macro layer for dual kobject/device attrs; RC6 residency readers; RPS freq getters/setters; threshold attrs; `slpc_ignore_eff_freq`, `slpc_power_profile`; throttle-reason bool attrs; media frequency factor and media RP0/RPn attrs; `intel_gt_sysfs_pm_init()`.
- Dependencies/integration: uses runtime PM, RC6/RPS helpers, GuC SLPC state, perf-limit registers, PCODE reads, GT defaults fields, and sysfs group/file creation APIs.
- Risks/study notes: this file is ABI-heavy; some parent-level attrs aggregate across GTs using min/max semantics, while GT-local attrs report per-GT values; write paths fan out to all GTs when invoked from legacy parent object; many attrs are conditional on `intel_uc_uses_guc_slpc()`, `HAS_RC6*`, or platform capabilities.
