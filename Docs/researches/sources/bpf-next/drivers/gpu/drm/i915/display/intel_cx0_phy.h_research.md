# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_cx0_phy.h

Source group: `group-001650-ec8ba5b75df9`
Grouped report: `Docs/researches/groups/group-001650-ec8ba5b75df9_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_cx0_phy.h`
- Purpose: public API for CX0 PHY operations, PLL control/readout, message-bus access helpers, signal programming, and TBT-specific helpers.
- Important symbols: `MB_WRITE_COMMITTED` / `MB_WRITE_UNCOMMITTED`, `intel_cx0pll_calc_state()`, `intel_cx0pll_readout_hw_state()`, `intel_cx0pll_dump_hw_state()`, `intel_cx0_phy_set_signal_levels()`, `intel_cx0_powerdown_change_sequence()`, `intel_mtl_tbt_*` helpers, `intel_cx0_pll_power_save_wa()`, and `intel_lnl_mac_transmit_lfps()`.
- Dependencies: forward declarations for encoder/display/PLL state types; consumers avoid including the large implementation.
- Integration role: this is the integration seam for encoder, DPLL, and link-training code that needs CX0-specific behavior.
- Risks: there are duplicate declarations for `intel_mtl_pll_disable_clock()`, and declarations for `intel_mtl_tbt_pll_enable()` / `intel_mtl_tbt_pll_disable()` are visible here but not implemented in the provided C file.
- Study notes: the header surface shows what the rest of i915 treats as “PHY services” versus internal implementation details.
