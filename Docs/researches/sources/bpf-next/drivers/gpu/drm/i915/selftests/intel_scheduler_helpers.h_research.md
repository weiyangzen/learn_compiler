# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/intel_scheduler_helpers.h

Source group: `group-001696-9468b903fc80`
Grouped report: `Docs/researches/groups/group-001696-9468b903fc80_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/intel_scheduler_helpers.h`
Declares small selftest helpers for scheduler policy manipulation and request waiting. `intel_selftest_saved_policy` snapshots engine scheduler knobs (`flags`, reset policy, `timeslice`, `preempt_timeout`); `enum selftest_scheduler_modify` selects targeted mutations like disabling hangcheck or forcing fast reset. Dependencies are core i915 types (`i915_request`, `intel_engine_cs`, `intel_gt`); integration role is test-only orchestration around engine selection, temporary policy override, restore, and request completion. Risk/study note: behavior is entirely in unseen `.c` code, so this header only shows the API contract and what policy state tests are expected to preserve.
