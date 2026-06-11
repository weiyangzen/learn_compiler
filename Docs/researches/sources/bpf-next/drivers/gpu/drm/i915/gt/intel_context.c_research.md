# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_context.c

Source group: `group-001675-41816f7b3cd4`
Grouped report: `Docs/researches/groups/group-001675-41816f7b3cd4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_context.c`
- Purpose: implements intel-context allocation, pin/unpin, active tracking, lifetime management, request creation, parent/child binding, runtime accounting, banning, and revocation.
- Important symbols: `intel_context_create()`, `intel_context_alloc_state()`, `__intel_context_do_pin/_ww()`, `__intel_context_do_unpin()`, `intel_context_create_request()`, `intel_context_prepare_remote_request()`, `intel_context_get_active_request()`, `intel_context_ban()`, `intel_context_revoke()`.
- Dependencies: GEM WW locking and pinning, engine/timeline/ring objects, `i915_active`, GuC state, PM wakerefs, request creation, tracepoints, and DRM client accounting.
- Integration role: core hardware-context management layer; schedulers, request creation, SSEU reconfiguration, breadcrumbs, and PM all depend on its pinning and lifecycle guarantees.
- Risks: pin/unpin path is subtle and spans object locks, active references, PM state, and async `sched_disable`; parallel/parent-child relations add extra lifetime constraints; request creation does lockdep surgery around timeline mutex nesting.
- Study notes: the critical path is `intel_context_pin()` -> `__intel_context_do_pin_ww()` -> engine ops hooks; that is the backbone of making a context executable.
