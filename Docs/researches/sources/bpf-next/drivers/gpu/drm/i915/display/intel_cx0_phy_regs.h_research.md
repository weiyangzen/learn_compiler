# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_cx0_phy_regs.h

Source group: `group-001650-ec8ba5b75df9`
Grouped report: `Docs/researches/groups/group-001650-ec8ba5b75df9_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_cx0_phy_regs.h`
- Purpose: register map and field definitions for CX0 PHY MMIO and internal PHY register programming, including msgbus transport, buffer/power/clock control, C10 VDR registers, C20 SRAM/VDR registers, and computed-PLL constants.
- Important symbols: `XELPDP_PORT_*` msgbus/power/clock registers, timeout constants, `PHY_C10_VDR_*`, `PHY_C20_*`, context SRAM address macros (`PHY_C20_A_*`, `PHY_C20_B_*`), and PLL field builders such as `MPLL_TX_CLK_DIV`, `MPLL_MULTIPLIER`, `PHY_C20_DP_RATE`.
- Configuration/details: register address selection depends on port class and display version through wrappers like `__xe2lpd_port_idx()` and `XELPDP_*()` macros; C20 address macros differ between MTL and XE2HPD.
- Dependencies: shared display limits/register-definition infrastructure from `intel_display_limits.h` and `intel_display_reg_defs.h`.
- Integration role: the entire `intel_cx0_phy.c` implementation is encoded against this header; it effectively defines the ABI between software sequences and PHY hardware layout.
- Risks: many macros encode generation-conditional register layouts and address arithmetic; mistakes in port-index selection or family-specific SRAM addresses would be difficult to diagnose from higher layers.
- Study notes: use this as a glossary when reading the enable sequence in `intel_cx0_phy.c`; the power-state and request/ack macros make the sequencing much easier to follow.
