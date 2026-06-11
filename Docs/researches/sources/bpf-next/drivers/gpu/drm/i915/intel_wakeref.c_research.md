# Research: sources/bpf-next/drivers/gpu/drm/i915/intel_wakeref.c

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/intel_wakeref.c`
- Purpose: implements higher-level wakeref objects that acquire/release runtime PM around subsystem-specific `get/put` callbacks, including async/deferred release and autosuspend extension.
- Important symbols: `__intel_wakeref_get_first()`, `__intel_wakeref_put_last()`, delayed-work put path, `intel_wakeref_auto*()`, and `intel_ref_tracker_show()`.
- Dependencies/integration: builds on `intel_runtime_pm_get/put`, workqueues/timers, optional debug tracking, and is used by runtime-PM-adjacent subsystems such as LMEM userfault autosuspend delay.
- Risks/study notes: first-acquire and last-release paths run callbacks under `wf->mutex`; callback failure retains or unwinds runtime PM refs. Deferred put scheduling is used when sleeping/locking is unsafe. `intel_wakeref_auto()` only extends an already-active RPM state and uses refcount+timer choreography to merge extensions.
