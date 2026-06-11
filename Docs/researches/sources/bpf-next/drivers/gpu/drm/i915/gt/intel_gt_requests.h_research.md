# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_requests.h

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_requests.h`
- Purpose: declarations for request retirement/watchdog support.
- Important symbols: `intel_gt_retire_requests_timeout()`, inline `intel_gt_retire_requests()`, engine retire init/add/fini, GT request lifecycle helpers.
- Dependencies/integration: imported by PM, init, and engine code.
- Risks/study notes: zero-timeout retire is intentionally non-blocking.
