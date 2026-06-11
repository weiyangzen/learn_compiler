# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_mg_phy_regs.h

Source group: `group-001663-1b37d7438444`
Grouped report: `Docs/researches/groups/group-001663-1b37d7438444_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_mg_phy_regs.h`
Purpose: register definitions for MG PHY lane/port programming, especially TX swing/de-emphasis, DP mode, refclock, PLL dividers, SSC, bias, and FIA DFLEX mapping. Important symbols: `MG_PHY_PORT_LN()` address generator, TX parameter/control registers, `PORT_TX_DFLEXDPMLE1()`, `MG_REFCLKIN_CTL`, `MG_CLKTOP2_*`, `MG_PLL_*`, and associated bitfield macros. Integration role: low-level hardware definitions for MG PHY programming code elsewhere. Study note: this file is pure register metadata; useful study path is grouping by function: TX drive, clock topology, PLL, and lane-mode mapping.
