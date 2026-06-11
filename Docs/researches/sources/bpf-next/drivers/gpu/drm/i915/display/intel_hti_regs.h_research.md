# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_hti_regs.h

Source group: `group-001663-1b37d7438444`
Grouped report: `Docs/researches/groups/group-001663-1b37d7438444_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_hti_regs.h`
Purpose: register definitions for HTI display ownership state. Important symbols: `HDPORT_STATE`, `HDPORT_DPLL_USED_MASK`, `HDPORT_DDI_USED(phy)`, and `HDPORT_ENABLED`. Integration role: ABI-like hardware contract shared by `intel_hti.c`. Study note: `intel_hti_dpll_mask()` depends on the encoded values coinciding with per-platform DPLL numbering.
