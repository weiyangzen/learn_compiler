# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_combo_phy_regs.h

Source group: `group-001649-54928522edd0`
Grouped report: `Docs/researches/groups/group-001649-54928522edd0_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_combo_phy_regs.h`
- Purpose: MMIO base addresses and bitfield definitions for combo PHY CL/COMP/PCS/TX/DPHY blocks.
- Important symbols/configuration: `_ICL_COMBOPHY()` selects the base per PHY; notable fields include `COMP_INIT`, `IREFGEN`, `PWR_DOWN_LN_*`, `DCC_MODE_SELECT_MASK`, and `ICL_PORT_TX_DW8_ODCC_CLK_*`.
- Dependencies/integration: consumed by `intel_combo_phy.c` and likely by link-training code elsewhere; built on `intel_display_reg_defs.h`.
- Risks/study notes: many macros encode lane/group/aux address families; mistakes here can silently point programming at the wrong PHY region. The header also captures which fields are per-lane vs per-group, which is crucial when reading the init code.
