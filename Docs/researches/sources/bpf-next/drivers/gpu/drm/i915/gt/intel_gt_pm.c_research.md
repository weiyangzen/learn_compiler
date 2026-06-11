# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_pm.c

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_pm.c`
- Purpose: GT runtime PM, suspend/resume, park/unpark, awake-time accounting, and post-suspend sanitization/reset orchestration.
- Important symbols: `intel_gt_pm_init_early()`, `intel_gt_pm_init()`, `__gt_unpark()`, `__gt_park()`, `gt_sanitize()`, `intel_gt_resume()`, `intel_gt_suspend_prepare()`, `intel_gt_suspend_late()`, `intel_gt_runtime_suspend/resume()`, `intel_gt_get_awake_time()`.
- Dependencies/integration: coordinates display power domain, wakeref core, RC6/RPS/LLC, uc reset/suspend/resume, engine resume/reset hooks, runtime PM, request retirement, and MCR semaphore sanitization.
- Risks/study notes: suspend path differentiates s2idle from deeper suspend states; `user_wakeref` is explicitly rebased across suspend/resume; resume always reinitializes HW before replaying work; wedged state may be cleared on resume if hardware reset likely occurred.
