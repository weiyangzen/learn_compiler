# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_snapshot.h

Source group: `group-001655-6bd2b6aff79c`
Grouped report: `Docs/researches/groups/group-001655-6bd2b6aff79c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_snapshot.h`
- Purpose: declares the snapshot capture/print/free API used for display diagnostics and crash-style reporting.
- Important details: the type is opaque outside the implementation, so callers only manage it through the three helper functions. Study note: the header exposes no mutation API, reinforcing that snapshots are immutable records.
