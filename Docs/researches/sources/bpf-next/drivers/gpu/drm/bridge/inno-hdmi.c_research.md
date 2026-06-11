# Research: sources/bpf-next/drivers/gpu/drm/bridge/inno-hdmi.c

Source group: `group-001616-178be53bb437`
Grouped report: `Docs/researches/groups/group-001616-178be53bb437_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/inno-hdmi.c`
A reusable Innosilicon HDMI transmitter library bridge, written to be bound by SoC-specific drivers via `inno_hdmi_bind()`. It handles HDMI register programming, PHY selection from platform data, EDID/DDC over a custom internal I2C adapter, HPD IRQ handling, AVI infoframe writes, timing setup, and CSC selection for RGB/YUV output.

Important symbols and configuration: `struct inno_hdmi` owns the bridge, MMIO registers, clocks, optional GRF, platform PHY tables, and a software DDC adapter implemented by `struct inno_hdmi_i2c`. `inno_hdmi_find_phy_config()` selects a PHY drive setting by pixel clock, falling back to `default_phy_config`. `inno_hdmi_setup()` is the central enable path: mute outputs, set HDMI/DVI mode, program timing, configure CSC, update connector HDMI infoframes, re-init DDC clock against TMDS rate, unmute, then power up the PHY. The CSC path uses hard-coded coefficient tables for RGB->YUV601, RGB->YUV709, and limited-range RGB. Bridge ops expose detect, EDID read, and HDMI infoframe callbacks; VSI support is stubbed with `drm_warn_once()`.

Dependencies and integration: integrates with DRM HDMI state/infoframe helpers, creates a DDC `i2c_adapter` for `drm_edid_read_ddc()`, and requires platform-provided PHY tables/ops through `struct inno_hdmi_plat_data`. It is not itself a platform driver; consumers call `inno_hdmi_bind()` and then attach the bridge to an encoder.

Risks and study notes: the internal DDC adapter only supports EDID-oriented access patterns and assumes single-byte writes are offset/segment setup. Several behaviors are hard-coded: RGB input, RGB888 output path setup, fixed PHY divider writes in timing configuration, and no HDMI VSI implementation. Clock-rate tolerance in `mode_valid()` depends on optional `refclk` rounding being within 0.5%.
