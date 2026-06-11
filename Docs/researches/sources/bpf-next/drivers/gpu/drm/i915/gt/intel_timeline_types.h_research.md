# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_timeline_types.h

Source group: `group-001679-75639331b571`
Grouped report: `Docs/researches/groups/group-001679-75639331b571_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_timeline_types.h`
- Purpose: structural definition of `struct intel_timeline`.
- Important fields: `fence_context`, `seqno`, `mutex`, atomic `pin_count` and `active_count`, HWSP mapping pointers/offset, `has_initial_breadcrumb`, outstanding request list, `last_request`, embedded `i915_active`, `sync` map, GT list links, refcount/RCU teardown state.
- Semantics: comments explicitly distinguish `pin_count` from `active_count`; the former is about GGTT/HWSP lifetime, the latter about request activity and active-list membership.
- Dependencies: list/kref/mutex/RCU kernel types and `i915_active_types.h`.
- Integration role: backing state consumed by the timeline implementation and any code that needs stable field access through the header.
- Risks/study notes: `hwsp_seqno` may point either into a mapped object or encode an offset before mapping; code using it must follow the initialization/pinning path.
