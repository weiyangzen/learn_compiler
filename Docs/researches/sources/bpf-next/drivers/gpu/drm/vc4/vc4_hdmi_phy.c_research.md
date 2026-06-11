# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_hdmi_phy.c

Source group: `group-001820-2809dd4a72dd`
Grouped report: `Docs/researches/groups/group-001820-2809dd4a72dd_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_hdmi_phy.c`
- Purpose: low-level TMDS PHY programming for VC4, VC5/BCM2711, and VC6/BCM2712 HDMI blocks.
- Important symbols/configuration:
  - Large macro set defines PHY bitfields for reset, power, PLL, calibration, RM offset, lane drive, and VC6 channel controls.
  - VC4 path is simple: `vc4_hdmi_phy_init/disable` mostly toggle resets; RNG helpers control PHY random generator power.
  - VC5 path computes PLL and drive settings dynamically: `phy_get_vco_freq()`, `phy_get_cp_current()`, `phy_get_rm_offset()`, `phy_get_vco_gain()`, static `vc5_hdmi_phy_settings[]`, and `vc5_hdmi_phy_init()`.
  - VC6 path uses a different programming model with `vc6_phy_get_vco_freq()`, `vc6_hdmi_phy_settings[]`, and `vc6_hdmi_phy_init()`.
- Dependencies:
  - Uses `HDMI_READ/WRITE` from `vc4_hdmi_regs.h` and lane mapping from `vc4_hdmi_variant`.
  - Consumes `conn_state->hdmi.tmds_char_rate` to select electrical settings.
- Integration role:
  - Called from the encoder pre-configure / powerdown path through variant callbacks. It is the hardware-specific endpoint after the generic HDMI core has chosen mode, bpc, and color format.
- Risks:
  - Tables are effectively silicon tuning data; accidental edits are high-risk and hard to validate without hardware.
  - VC6 disable is currently empty (`vc6_hdmi_phy_disable()`), unlike VC4/VC5; that asymmetry is worth understanding before changing powerdown behavior.
  - Programming order is critical: reset, PLL/RM setup, lane controls, then power-up/reset release.
- Study notes:
  - For VC5/VC6, focus on how TMDS rate drives table selection and VCO divider choice; the rest is mostly field packing.
  - Compare lane mapping use against variant definitions to see why HDMI0/HDMI1 differ on BCM2711.
