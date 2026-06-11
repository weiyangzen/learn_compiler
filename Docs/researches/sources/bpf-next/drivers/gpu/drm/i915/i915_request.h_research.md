# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_request.h

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_request.h`
- Purpose: request object definition and fast-path inline state helpers.
- Important symbols/config: `struct i915_request`, fence flag enum (`I915_FENCE_FLAG_ACTIVE`, `..._PQUEUE`, `..._INITIAL_BREADCRUMB`, `..._BOOST`, etc.), request wait flags (`I915_WAIT_INTERRUPTIBLE`, `I915_WAIT_PRIORITY`, `I915_WAIT_ALL`), `RQ_TRACE`, reference helpers, state helpers (`i915_request_started/completed/is_active/is_ready/is_running`).
- Dependencies/integration: pulls together GEM context, engine, timeline, scheduler, selftest, SW fence, and VMA resource types. This is the central interface shared by submission, retirement, scheduling, sync, and debugging code.
- Risks: many helpers rely on specific locking contexts or RCU protection (`i915_request_timeline()`, `hwsp_seqno()` access). The struct is explicitly reused via `SLAB_TYPESAFE_BY_RCU`; fields must be reinitialized carefully and cannot be assumed zeroed.
- Study notes: the comments are unusually valuable; they explain why multiple fence phases exist and why “started”, “active”, and “completed” are distinct.
