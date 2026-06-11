# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_hdmi_enc.c

Source group: `group-001807-f5c6b01db87b`
Grouped report: `Docs/researches/groups/group-001807-f5c6b01db87b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_hdmi_enc.c`
Purpose: componentized DRM HDMI encoder/connector driver for older Allwinner SoCs; it owns mode validation, EDID/DDC hookup, HPD polling, AVI infoframe writes, optional CEC pin ops, and SoC-specific `sun4i_hdmi_variant` register-field/PLL/pad setup data. Integration: binds clocks, reset, MMIO regmap, TMDS clock, internal HDMI I2C adapter, connector/encoder objects, then programs timings and packet control in `sun4i_hdmi_enable()` using DRM atomic connector HDMI state and display info.
Risks/study notes: HDMI VSI handling and AVI clear are explicitly unimplemented; mode acceptance is capped at 165 MHz and depends on `clk_round_rate()` tolerance; many pad/PLL values are hardware magic, and the variant table is the real portability boundary for DDC/TMDS/PLL behavior.
