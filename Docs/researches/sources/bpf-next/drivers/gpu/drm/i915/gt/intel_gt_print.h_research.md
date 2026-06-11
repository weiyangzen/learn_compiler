# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_print.h

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_print.h`
- Purpose: GT-scoped logging macros that prefix messages with `GT%u`.
- Important symbols: `gt_err`, `gt_warn`, `gt_dbg`, `gt_probe_error`, `gt_WARN*`, rate-limited variants.
- Dependencies/integration: wraps DRM logging APIs and uses `gt->info.id`/`gt->i915->drm`.
- Risks/study notes: `gt_probe_error()` currently aliases `gt_err()` only; macros centralize GT identity in logs.
