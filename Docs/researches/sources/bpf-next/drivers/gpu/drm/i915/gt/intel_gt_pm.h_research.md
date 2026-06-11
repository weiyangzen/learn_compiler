# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_pm.h

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_pm.h`
- Purpose: inline wakeref-centric PM API for GTs plus suspend/resume declarations.
- Important symbols: `intel_gt_pm_is_awake()`, `intel_gt_pm_get/put()`, `intel_gt_pm_get_if_awake()`, `with_intel_gt_pm`, `with_intel_gt_pm_if_awake`, `intel_gt_pm_wait_for_idle()`, `is_mock_gt()`.
- Dependencies/integration: wraps generic `intel_wakeref` with GT-specific naming and tracking.
- Risks/study notes: async put helper is exposed for “if awake” patterns; selftest-only mock GT detection relies on `gt->awake` sentinel.
