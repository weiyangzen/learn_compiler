# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_mmio_range.c

Source group: `group-001690-b3676bad382f`
Grouped report: `Docs/researches/groups/group-001690-b3676bad382f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_mmio_range.c`
Purpose: trivial helper to test whether an MMIO address belongs to any range in a sentinel-terminated table. Key symbol: `i915_mmio_range_table_contains()`. Integration role: shared utility for register-range allowlists or special MMIO tables. Study note: termination relies on a `{0,0}` entry, so zero cannot represent a real range start/end pair in these tables.
