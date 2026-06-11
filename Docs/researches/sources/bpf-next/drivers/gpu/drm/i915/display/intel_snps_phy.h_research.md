# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_snps_phy.h

Source group: `group-001667-7de8329cb638`
Grouped report: `Docs/researches/groups/group-001667-7de8329cb638_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_snps_phy.h`
- Purpose: exported interface for SNPS PHY support and MPLLB management.
- Important symbols/configuration:
  - Calibration and PSR hooks: `intel_snps_phy_wait_for_calibration()`, `intel_snps_phy_update_psr_power_state()`.
  - PLL lifecycle: `intel_mpllb_calc_state()`, `intel_mpllb_enable()`, `intel_mpllb_disable()`, `intel_mpllb_readout_hw_state()`, `intel_mpllb_calc_port_clock()`.
  - Signal/verification helpers: `intel_snps_phy_set_signal_levels()`, `intel_mpllb_state_verify()`.
- Dependencies: forward declarations for encoder/CRTC/display/MPLLB state types.
- Integration role: defines the callable surface between generic display modeset code and SNPS-specific PHY/PLL handling.
- Risks:
  - API is low-level and sequencing-sensitive; callers need to choose the right moment in the modeset sequence.
- Study notes:
  - This header cleanly separates “PHY programming” from “HDMI PLL math,” which lives in the separate HDMI PLL header.
