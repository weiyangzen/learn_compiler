# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_ioctl.c

Source group: `group-001690-b3676bad382f`
Grouped report: `Docs/researches/groups/group-001690-b3676bad382f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_ioctl.c`
Purpose: houses small standalone ioctls, currently only safe register reads. Key symbols: `struct reg_whitelist`, `reg_read_whitelist[]`, and `i915_reg_read_ioctl()`. Dependencies/integration: validates requested offsets against a generation-bounded whitelist, acquires runtime PM, then performs size-appropriate `intel_uncore_read*()` access including the 8-byte workaround path. Risks/study notes: the whitelist is the security boundary; offset alignment and allowed sizes are checked aggressively, so extending this file means thinking about MMIO exposure rather than generic ioctl plumbing.
