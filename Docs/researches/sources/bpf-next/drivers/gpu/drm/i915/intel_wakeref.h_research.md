# Research: sources/bpf-next/drivers/gpu/drm/i915/intel_wakeref.h

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/intel_wakeref.h`
- Purpose: public wakeref API and data structures for refcounted subsystem wake management.
- Important symbols/config: `struct intel_wakeref`, `struct intel_wakeref_ops`, `intel_wakeref_get/put*()`, `intel_wakeref_lock/unlock`, debug tracking helpers, `INTEL_WAKEREF_DEF`, and `struct intel_wakeref_auto`.
- Dependencies/integration: depends on mutexes, delayed work, timers, ref trackers, and runtime PM; used by various i915 subcomponents to piggyback on device power state.
- Risks/study notes: `INTEL_WAKEREF_DEF` is an error-pointer sentinel and is normalized in tracker free paths. The API splits “ordinary put” from async/delayed put, so callers must pick a context-safe release path.
