# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_irq.h

Source group: `group-001653-4f6df4e31c63`
Grouped report: `Docs/researches/groups/group-001653-4f6df4e31c63_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_irq.h`
- Purpose: public declarations for display IRQ control, vblank ops, reset/postinstall hooks, pipestat helpers, error IRQ helpers, and snapshot capture.
- Important symbols/configuration: exported per-generation enable/disable/reset functions; `gen8_irq_power_well_post_enable()`/`pre_disable()`; `intel_display_irq_snapshot_*()` interface.
- Dependencies: forward declarations and `intel_display_limits.h`.
- Integration role: allows the rest of the display stack and parent driver to call generation-appropriate IRQ routines without seeing implementation details.
- Risks: many functions are generation-specific but exposed uniformly; misuse is possible if callers do not gate on platform/version first.
- Study notes: this header is most useful as an index into `intel_display_irq.c`.
