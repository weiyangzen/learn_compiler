# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_timeline.h

Source group: `group-001679-75639331b571`
Grouped report: `Docs/researches/groups/group-001679-75639331b571_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_timeline.h`
- Purpose: public timeline API plus lightweight inline wrappers for refcounting and syncmap usage.
- Important symbols: creation, refcounting, pin/enter/exit/unpin, seqno allocation, HWSP read, GT timeline init/fini/show, sync tracking helpers `intel_timeline_sync_set()` and `intel_timeline_sync_is_later()`, and `intel_timeline_is_last()`.
- Dependencies: `i915_active.h`, `i915_syncmap.h`, `intel_timeline_types.h`.
- Integration role: shared interface for request, engine, and dependency code to manipulate timelines without exposing implementation internals.
- Risks/study notes: `__intel_timeline_pin()` is a low-level helper assuming the timeline is already pinned; normal callers should prefer `intel_timeline_pin()`.
