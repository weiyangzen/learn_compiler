# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_hti.c

Source group: `group-001663-1b37d7438444`
Grouped report: `Docs/researches/groups/group-001663-1b37d7438444_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_hti.c`
Purpose: reads HTI-reserved display resource state and exposes helpers to query whether HTI consumes PHYs or DPLLs. Important symbols: `intel_hti_init()` snapshots `HDPORT_STATE`, `intel_hti_uses_phy()` tests `HDPORT_DDI_USED(phy)`, and `intel_hti_dpll_mask()` extracts reserved DPLL bits with `REG_FIELD_GET`. Dependencies: display info flags, MMIO read helper, and HTI register definitions. Integration role: lets later display bring-up avoid resources reserved by HTI firmware/hardware. Risk/study note: behavior is entirely driven by one latched register; correctness depends on platform-specific bit meanings matching `intel_hti_regs.h`.
