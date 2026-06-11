# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_request.c

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_request.c`
- Purpose: core lifecycle implementation for GPU requests/fences: allocation, submission, dependency wiring, retirement, waiting, error marking, watchdogs, and debug display.
- Important symbols/config: `i915_fence_ops`, `__i915_request_create()`, `__i915_request_submit()/unsubmit()`, `i915_request_retire()`, `i915_request_wait_timeout()`, semaphore emission (`__emit_semaphore_wait()`), execute-callback path (`execute_cb`, `__await_execution()`), watchdog helpers, slab caches `slab_requests`/`slab_execute_cbs`.
- Dependencies/integration: tightly coupled to `intel_context`, `intel_engine`, `intel_timeline`, `i915_sw_fence`, scheduler nodes, RPS boosting, breadcrumbs, ring emission, and tracepoints. Uses dma-fence as public synchronization surface and i915_sw_fence for internal phase ordering.
- Risks: heavy concurrency/RCU assumptions. Allocation intentionally avoids zeroing because lockless RCU lookups may see recycled request memory. Active/submit/complete states are split across SW fence state, dma-fence flags, HW seqno, and engine lists; incorrect ordering here risks UAF, missed wakeups, or false completion.
- Study notes: good reading path is `i915_request_create()` → `__i915_request_commit()` → `i915_request_add()` → `submit_notify()`/`__i915_request_submit()` → `i915_request_retire()`. Pay special attention to comments around virtual engines, preempt-to-busy, and semaphore fallback heuristics.
