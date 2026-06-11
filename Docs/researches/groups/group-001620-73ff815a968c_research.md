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

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi.h`
Purpose: register map and bitfield catalog for the Synopsys DW HDMI controller and its integrated PHY/audio/I2C blocks.

- Important symbols: register offsets are grouped by functional block (`IH_*`, `TX_*`, `VP_*`, `FC_*`, `PHY_*`, `AUD_*`, `MC_*`, `CSC_*`, `I2CM_*`). The anonymous `enum` defines many bit encodings consumed by `dw-hdmi.c`.
- PHY support: includes internal PHY I2C register addresses and the HDMI 3D TX PHY register space/constants used by `hdmi_phy_configure_dwc_hdmi_3d_tx()`.
- Configuration relevance: `HDMI_CONFIG0_*`, `HDMI_CONFIG3_*`, `HDMI_PRODUCT_ID*`, and `HDMI_DESIGN/REVISION_ID` are the hardware capability probes that drive runtime feature selection.
- Dependencies: this header is tightly coupled to `dw-hdmi.c`; many macros encode register layouts rather than standalone abstractions.
- Integration role: ABI-like hardware definition layer. Any port, PHY tweak, or debug work in the driver routes through these offsets/masks.
- Risks: the file mixes register addresses, masks, values, and hardware comments in one namespace; misuse is easy because many fields are raw literals. Typos here would silently corrupt unrelated hardware programming.
- Study notes: read it block-by-block alongside the write sequences in `dw-hdmi.c`; the most important groups are `FC_INVIDCONF`, `VP_CONF`, `CSC_*`, `PHY_CONF0`, `AUD_CTS/N`, and interrupt masks/status.

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-mipi-dsi.c`
Purpose: generic Synopsys DW MIPI DSI host/bridge driver for the older controller generation, with DRM bridge integration and optional dual-DSI operation.

- Important symbols: `struct dw_mipi_dsi` stores controller state plus optional `master/slave` links. Exported APIs are `dw_mipi_dsi_probe/remove/bind/unbind/set_slave/get_bridge`.
- Host path: `dw_mipi_dsi_host_attach/detach/transfer()` implement MIPI DSI host operations. `dw_mipi_dsi_write()` and `dw_mipi_dsi_read()` access generic packet FIFOs, while `dw_mipi_message_config()` switches LP/HS command behavior per message.
- Bridge path: `mode_set` caches the adjusted mode; `atomic_pre_enable` programs clocks/PHY/timings and leaves the link in command mode; `atomic_enable` switches to video mode; `atomic_post_disable` unwinds power and clocks.
- Timing/config: `dw_mipi_dsi_init()`, `dw_mipi_dsi_dpi_config()`, `dw_mipi_dsi_video_packet_config()`, `dw_mipi_dsi_line_timer_config()`, `dw_mipi_dsi_vertical_timing_config()`, and `dw_mipi_dsi_dphy_timing_config()` translate DRM mode + DSI format into controller/PHY programming.
- Dependencies: DRM bridge + MIPI DSI host frameworks, platform `dw_mipi_dsi_plat_data` with mandatory PHY ops (`init`, `get_lane_mbps`, `get_timing`) and optional host/mode helpers, runtime PM, optional reset control, optional debugfs.
- Integration role: reusable controller core used by SoC-specific wrappers that provide PHY math and possibly bus format negotiation/mode fixups.
- Risks: several `TODO` comments admit incomplete algorithms, especially non-burst packet sizing, timeout computations, and panel-dependent LP behavior. Many PHY callback failures only emit debug logs and continue. Dual-DSI mirrors packets/config to the slave but centralizes reads on the master, so split-link corner cases deserve scrutiny.
- Study notes: the high-level enable sequence is `bridge pre_enable -> dw_mipi_dsi_mode_set() -> PHY init/enable -> wait two frames -> command mode`, then `atomic_enable -> video mode`. Debugfs can force video pattern generator bits directly in `DSI_VID_MODE_CFG`.

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-mipi-dsi2.c`
Purpose: generic Synopsys DW MIPI DSI2 host/bridge driver for the newer DSI2 controller, exposing manual-mode setup, CRI command I/O, PHY ratio programming, and DRM bridge integration.

- Important symbols: `struct dw_mipi_dsi2`; exported APIs `dw_mipi_dsi2_probe/remove/bind/unbind`. Key mode helpers are `dw_mipi_dsi2_set_cmd_mode()`, `dw_mipi_dsi2_set_vid_mode()`, and `dw_mipi_dsi2_set_data_stream_mode()`.
- Host path: `dw_mipi_dsi2_host_transfer()` toggles LPDT command handling, builds a `mipi_dsi_packet`, waits for CRI FIFO availability, writes header/payload through `DSI2_CRI_TX_*`, and optionally reads back via `DSI2_CRI_RX_*`.
- Bridge path: similar to the older DSI driver but simpler: `atomic_pre_enable` powers/programs the core and leaves it in command mode, `atomic_enable` selects video or data-stream mode, `atomic_post_disable` resets packet config and powers down.
- PHY/config math: `dw_mipi_dsi2_phy_clk_mode_cfg()`, `dw_mipi_dsi2_phy_ratio_cfg()`, `dw_mipi_dsi2_lp2hs_or_hs2lp_cfg()`, and `dw_mipi_dsi2_phy_init()` compute clock dividers, `IPI_RATIO`, `SYS_RATIO`, and LP/HS timings from `lane_mbps`, `sys_clk`, and the cached DRM mode.
- Dependencies: regmap-backed MMIO, platform `dw_mipi_dsi2_plat_data` with mandatory PHY ops and optional bridge/mode helpers, DRM bridge + MIPI DSI host frameworks, runtime PM, `pclk` and `sys` clocks, optional APB reset.
- Integration role: newer-generation controller core; compared with `dw-mipi-dsi.c`, more of the interface is modeled through regmap and explicit mode-controller states.
- Risks: no dual-DSI support here; several comments indicate missing steps (`phy configuration 8-10`, deskew assumptions, limited work-mode description). Error handling is mixed: some failures abort, others only log. `CMD_TX_MODE` is defined twice, hinting at copy/paste fragility.
- Study notes: focus on the manual-mode initialization flow in `dw_mipi_dsi2_mode_set()`: soft reset, manual mode, PHY init, PHY power-on, TX option set, clock-type update, power-up, command mode, then IPI setup.

## `sources/bpf-next/drivers/gpu/drm/bridge/tc358762.c`
Purpose: Toshiba TC358762 bridge driver converting single-lane MIPI DSI input to DPI output, implemented as a downstream DRM bridge attached to a MIPI DSI peripheral.

- Important symbols: `struct tc358762` stores regulator/reset/panel bridge state plus deferred write error status. `tc358762_write()` sends 16-bit register address + 32-bit payload over generic DSI writes.
- Initialization: `tc358762_init()` programs PPI/DSI start registers, minimal lane timing, LCD control polarity/format bits, and `SYSCTRL`, then starts PPI and DSI RX.
- Bridge lifecycle: `atomic_pre_enable` powers regulator and deasserts reset, `atomic_enable` runs register init, `atomic_post_disable` asserts reset and disables the regulator. `mode_set` caches the DRM mode for sync polarity bits.
- Dependencies: MIPI DSI peripheral attachment, one required regulator (`vddc`), optional reset GPIO, downstream panel bridge via DT graph, DRM atomic bridge helpers.
- Integration role: leaf bridge between the SoC’s DSI host and a DPI panel/bridge. Probe hardcodes `lanes = 1`, `RGB888`, and a video-sync-pulse/LPM/HSE mode profile.
- Risks: the file explicitly notes guessed LCDC/DPI register semantics and a TODO about dual-lane mode. There is no readback/verification beyond accumulated error codes, and init waits are fixed sleeps.
- Study notes: this driver is small and mostly a register script. Review `LCDCTRL` programming and the power/reset ordering if bring-up problems appear.

## `sources/bpf-next/drivers/gpu/drm/bridge/tc358764.c`
Purpose: Toshiba TC358764 bridge driver converting 4-lane MIPI DSI input to LVDS output, modeled as a DRM bridge on a MIPI DSI peripheral.

- Important symbols: `struct tc358764` keeps bulk supplies, reset GPIO, next bridge, and sticky error state. `tc358764_read/write()` perform register access over generic DSI transactions; `tc358764_init()` is the main hardware script.
- Initialization: programs PPI BTA/LPX counters, enables four data lanes plus clock lane in both PPI and DSI blocks, starts DSI RX, configures video path polarity/format, resets LVDS PHY and LCD block, assigns LVDS mux bit ordering, and enables LVDS output.
- Power/reset flow: `pre_enable` enables all supplies, delays, resets the chip, and initializes it; `post_disable` resets again, delays, then disables supplies.
- Dependencies: MIPI DSI attach, three required supplies (`vddc`, `vddio`, `vddlvds`), mandatory reset GPIO, downstream bridge from DT, DRM bridge API.
- Integration role: downstream protocol converter from DSI to LVDS; probe hardcodes 4 lanes, RGB888, video-burst, auto-vertical, and LPM mode flags for the DSI peripheral.
- Risks: initialization is heavily magic-value-driven, especially LVDS muxing and PHY fields. `tc358764_read()` mutates `addr` endianness before logging, so debug output is slightly misleading. The bridge uses legacy non-atomic `pre_enable/post_disable` hooks, unlike some newer drivers nearby.
- Study notes: for display mapping issues, inspect the `LV_MX*` programming first; for power sequencing issues, inspect `tc358764_pre_enable()` and `tc358764_reset()` timing.
