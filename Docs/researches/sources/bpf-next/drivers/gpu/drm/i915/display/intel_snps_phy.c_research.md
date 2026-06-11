# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_snps_phy.c

Source group: `group-001667-7de8329cb638`
Grouped report: `Docs/researches/groups/group-001667-7de8329cb638_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_snps_phy.c`
- Purpose: i915 support for Synopsys PHYs, centered on PHY calibration, signal-level programming, and MPLLB PLL state selection/programming/readout for DP/eDP/HDMI.
- Important symbols/configuration:
  - PHY utility hooks: `intel_snps_phy_wait_for_calibration()`, `intel_snps_phy_update_psr_power_state()`, `intel_snps_phy_set_signal_levels()`.
  - Large precomputed PLL tables:
    - DP: `dg2_dp_*`
    - eDP: `dg2_edp_*`
    - HDMI: `dg2_hdmi_*`
  - Table selection and fallback: `intel_mpllb_tables_get()`, `intel_mpllb_calc_state()`.
  - Hardware sequencing: `intel_mpllb_enable()`, `intel_mpllb_disable()`.
  - Readback/verification: `intel_mpllb_calc_port_clock()`, `intel_mpllb_readout_hw_state()`, `intel_mpllb_state_verify()`.
- Dependencies: MMIO helpers (`intel_de_*`), DDI buffer translation, DRM logging, SNPS PHY register definitions, and HDMI PLL runtime calculator from `intel_snps_hdmi_pll.c`.
- Integration role: this is the SNPS-PHY-specific clock/control layer under encoder modesets. It either looks up exact register recipes or computes them, writes them to hardware in the documented order, and verifies the result on DG2.
- Risks:
  - The file is dominated by magic precomputed tables; maintenance risk is primarily data integrity rather than control-flow bugs.
  - `intel_mpllb_calc_state()` does exact `port_clock` matching against tables, so unsupported clocks fail unless HDMI fallback is available.
  - `intel_mpllb_calc_port_clock()` has a visible hardcoded `if (0)` branch for refclk selection; as written it always assumes 100 MHz refclk, which is safe only for the visible path.
  - Enable/disable sequencing is hardware-order dependent and partially relies on firmware/CDCLK cooperation for voltage changes.
- Study notes:
  - The doc comment at top explains the architecture: SNPS PHY uses a dedicated per-port MPLLB instead of the shared DPLL framework.
  - For HDMI, this file prefers static “known-good” table entries and only falls back to the calculator for missing frequencies.
