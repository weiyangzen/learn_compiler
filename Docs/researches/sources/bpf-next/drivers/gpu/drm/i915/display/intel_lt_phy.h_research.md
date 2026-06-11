# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_lt_phy.h

Source group: `group-001663-1b37d7438444`
Grouped report: `Docs/researches/groups/group-001663-1b37d7438444_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_lt_phy.h`
Purpose: exported LT PHY interface for PLL calc/enable/disable, signal levels, state readout/compare, HDMI state synthesis, and debug verification. Integration role: consumed by DPLL manager and encoder/PHY control code. Study note: both generic LT PHY and Xe3-specific wrapper entry points are exposed (`intel_xe3plpd_pll_enable/disable`).
