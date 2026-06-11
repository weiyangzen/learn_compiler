# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_slpc.h

Source group: `group-001683-5c89e45ccb69`
Grouped report: `Docs/researches/groups/group-001683-5c89e45ccb69_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_slpc.h`
- Purpose: public SLPC API and lightweight capability predicates.
- Important symbols: `intel_guc_slpc_is_supported/wanted/used`, lifecycle functions, min/max/boost setters, state-printing, strategy/media/power-profile setters, and waiter management.
- Integration/study notes: the header exposes a broad control surface but keeps the shared-memory layout and internal synchronization private to the implementation and `slpc_types.h`.
