# Research: sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi.c

Source group: `group-001620-73ff815a968c`
Grouped report: `Docs/researches/groups/group-001620-73ff815a968c_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi.c`
Purpose: core Synopsys DesignWare HDMI TX bridge driver implementing DRM bridge/connector behavior, HDMI/DDC I2C access, PHY bring-up, audio clocking, infoframes, hotplug, EDID, CEC/audio child-device registration, and platform glue integration.

- Important symbols: `struct dw_hdmi` is the central state bag; `hdmi_writeb/readb/modb` abstract regmap access with `reg_shift`; `dw_hdmi_probe/remove/bind/unbind/resume` are the exported lifecycle entry points.
- Video pipeline: `dw_hdmi_setup()` sequences AV composer, PHY init, CSC, packetizer, sampling, HDCP config, infoframes, and overflow workaround. Format negotiation is driven by `dw_hdmi_bridge_atomic_get_output_bus_fmts()` and `dw_hdmi_bridge_atomic_get_input_bus_fmts()`.
- Audio path: `hdmi_compute_n()`, `hdmi_set_clk_regenerator()`, `dw_hdmi_audio_enable/disable()`, and per-backend callbacks (`*_ahb_*`, `*_i2s_*`, `*_gp_*`) manage CTS/N, layout, channel metadata, and clock gating. Audio backend devices are spawned from hardware config bits.
- DDC/I2C: internal controller is wrapped as an `i2c_adapter` via `dw_hdmi_i2c_adapter()`. `dw_hdmi_i2c_xfer()` supports segmented EDID reads but explicitly rejects DDC/CI (`0x37`). There is a board-specific unwedge hack using pinctrl state switching.
- PHY/SCDC/HPD: `dw_hdmi_detect_phy()` picks built-in Synopsys PHY support vs platform vendor PHY ops. `dw_hdmi_support_scdc()` gates HDMI 2.0 scrambling/high-TMDS handling; `dw_hdmi_set_high_tmds_clock_ratio()` and `hdmi_av_composer()` program SCDC and scrambler state. IRQ path splits hardirq/threaded handling for I2C completion and HPD/RX sense.
- Dependencies: DRM bridge/connector/EDID/SCDC helpers, Linux I2C/regmap/clk/pinctrl/CEC subsystems, platform `dw_hdmi_plat_data`, optional downstream bridge from DT graph, and child modules declared in `dw-hdmi-audio.h` / `dw-hdmi-cec.h`.
- Integration role: this file is the reusable controller core for SoC glue drivers; platform code supplies PHY tables, mode validation, optional custom PHY ops, optional regmap, and optional downstream bridge.
- Risks: many behaviors are hardware-version-sensitive (`version`, `config0/3`, PHY type). Several comments mark incomplete areas (`TOFIX`, 4:2:0 PHY tables, DDC/CI blacklist). State is concurrency-heavy (`mutex`, `spinlock`, IRQ completion), so ordering bugs are plausible. Some runtime failures are only logged and execution continues.
- Study notes: the main control flow is `probe -> detect phy/init hw -> bridge atomic_enable -> dw_hdmi_poweron -> dw_hdmi_setup`. For format/audio issues, inspect `hdmi_data` population in bridge atomic check plus `hdmi_av_composer()`, `hdmi_video_packetize()`, and `hdmi_video_csc()` together.
