# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_requests.c

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_requests.c`
- Purpose: request/timeline retirement machinery, engine retire work, periodic GT retirement work, and watchdog timeout handling.
- Important symbols: `intel_gt_retire_requests_timeout()`, `intel_engine_add_retire()`, `engine_retire()`, `flush_submission()`, `intel_gt_init_requests()`, `intel_gt_unpark_requests()`, `intel_gt_watchdog_work()`.
- Dependencies/integration: integrates timelines, fences, engine submission flush hooks, GT PM awake state, unordered workqueue, and request cancelation on watchdog expiry.
- Risks/study notes: retirement is best-effort under heavy locking contention; timeline pin/unpin via `active_count` plus deferred free is subtle; watchdog cancels incomplete requests after logging fence/timeline identifiers.
