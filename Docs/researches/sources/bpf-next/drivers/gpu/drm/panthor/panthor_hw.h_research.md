# Research: sources/bpf-next/drivers/gpu/drm/panthor/panthor_hw.h

Source group: `group-001768-53872ce190d6`
Grouped report: `Docs/researches/groups/group-001768-53872ce190d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_hw.h`
- Purpose: small hardware-abstraction interface for per-generation operations.
- Important symbols: `struct panthor_hw_ops`, `struct panthor_hw`, init/profiling registration prototypes, and inline wrappers for soft reset and L2 power ops; `panthor_hw_has_pwr_ctrl()` gates arch-14+ behavior.
- Integration role: lets the rest of the driver call uniform reset/power operations without open-coding architecture checks.
- Study notes: abstraction is narrow and currently focused on reset/L2/power-trace behavior rather than full register differences.
