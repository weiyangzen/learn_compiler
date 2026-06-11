# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_regs.h

Source group: `group-001655-6bd2b6aff79c`
Grouped report: `Docs/researches/groups/group-001655-6bd2b6aff79c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_regs.h`
- Purpose: central MMIO register map for the i915 display block across many generations; it defines offsets plus field encodings for clocks/PLLs, pipe/transcoder timing, hotplug, interrupts, DDI/DP, power wells, scalers, and workaround/chicken registers.
- Important details: everything is macro-based on helpers from `intel_display_reg_defs.h` such as `_MMIO*`, `REG_BIT`, `REG_FIELD_PREP`, and `_PICK*`; integration is broad because higher-level modeset, IRQ, PHY, power, and WA code all program these names instead of raw addresses. Risks/study notes: semantics are highly generation-specific, many names alias the same bits/registers under different platform meanings, and helpers often encode “width-1” or port/pipe/transcoder selection, so misuse is easy if the caller ignores platform context.
