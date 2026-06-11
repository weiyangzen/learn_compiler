# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_dsb_buffer.h

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_dsb_buffer.h`
Purpose and integration: declaration-only header exporting `i915_display_dsb_interface` to display code.

Important symbols/config: the sole symbol is `extern const struct intel_display_dsb_interface i915_display_dsb_interface;`.

Risks and study notes: semantics live entirely in `i915_dsb_buffer.c`; this header just marks the interface boundary.
