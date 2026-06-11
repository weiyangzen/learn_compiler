# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_pm.h

Source group: `group-001675-41816f7b3cd4`
Grouped report: `Docs/researches/groups/group-001675-41816f7b3cd4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_pm.h`
- Purpose: inline API for engine wakeref operations and safe kernel-request creation.
- Important symbols: `intel_engine_pm_{is_awake,get,put,get_if_awake,put_async,put_delay,flush}`, `intel_engine_pm_might_get/put()`, `intel_engine_create_kernel_request()`.
- Dependencies: engine/request/GT PM types and `intel_wakeref`.
- Integration role: convenience layer used broadly by request, heartbeat, context, and breadcrumb code to serialize with engine runtime PM.
- Risks: the special comment on `intel_engine_create_kernel_request()` matters: kernel-context use outside the PM barrier must wrap its own engine wakeref.
- Study notes: small header, but the inline helpers encode the expected PM discipline for engine-facing code.
