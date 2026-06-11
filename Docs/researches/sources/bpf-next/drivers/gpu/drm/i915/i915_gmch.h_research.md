# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_gmch.h

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_gmch.h`
Purpose and integration: declaration header for GMCH bridge/MCHBAR setup helpers.

Important symbols/config: exports bridge setup, BAR setup, and BAR teardown.

Risks and study notes: pair with `i915_driver_mmio_probe()`/`release()` to understand actual lifecycle use.
