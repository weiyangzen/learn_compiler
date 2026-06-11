# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_pch_refclk.h

Source group: `group-001664-929da7cfa910`
Grouped report: `Docs/researches/groups/group-001664-929da7cfa910_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pch_refclk.h`
- Purpose: declarations for PCH refclk helpers with `I915`-gated no-op stubs.
- Important symbols: `lpt_program_iclkip()`, `lpt_disable_iclkip()`, `lpt_get_iclkip()`, `lpt_iclkip()`, `intel_init_pch_refclk()`, `lpt_disable_clkout_dp()`.
- Dependencies/integration: used by PCH display bring-up/readout code.
- Risks/study notes: header clearly splits generic init from LPT-specific runtime helpers.
