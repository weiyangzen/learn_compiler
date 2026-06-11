# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_slpc_types.h

Source group: `group-001683-5c89e45ccb69`
Grouped report: `Docs/researches/groups/group-001683-5c89e45ccb69_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_slpc_types.h`
- Purpose: concrete runtime state container for SLPC.
- Important symbols: `struct intel_guc_slpc` fields for GGTT-backed shared page, support/selection flags, fused/platform frequency caps, softlimits, power/media settings, boost bookkeeping, mutex, and work item; `SLPC_RESET_TIMEOUT_MS`.
- Integration/study notes: this struct is the bridge between firmware-facing shared memory and driver policy; the separate `num_waiters`/`boost_work` fields make the waitboost mechanism visible even without reading the implementation.
