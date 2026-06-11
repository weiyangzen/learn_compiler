# Research: sources/bpf-next/drivers/gpu/drm/tegra/dsi.c

Source group: `group-001809-14c2a05d1e7a`
Grouped report: `Docs/researches/groups/group-001809-14c2a05d1e7a_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/dsi.c`
Purpose: Tegra MIPI DSI host/output driver. It implements connector/encoder glue, ganged dual-DSI support, mode-to-clock/timing translation, host packet transfer, pad calibration, runtime PM, and host1x client integration.

Important symbols/configuration:
- Connector state extension: `tegra_dsi_state` stores D-PHY timing, clocks, refresh, lane count, format, mul/div.
- Enable/disable path: `tegra_dsi_encoder_enable()/disable()`, with `tegra_dsi_prepare()/unprepare()`.
- Mode/config translation: `tegra_dsi_get_muldiv()`, `tegra_dsi_get_format()`, `tegra_dsi_configure()`, `tegra_dsi_encoder_atomic_check()`.
- PHY/pad control: `tegra_dsi_set_phy_timing()`, `tegra_dsi_pad_calibrate()`, `tegra_dsi_set_timeout()`.
- Host transfer path: `tegra_dsi_host_transfer()`, `tegra_dsi_transmit()`, `tegra_dsi_wait_for_response()`, `tegra_dsi_read_response()`.
- Ganged mode: `tegra_dsi_ganged_probe()`, `tegra_dsi_ganged_setup()`, master/slave fields.

Dependencies:
- Linux clk/reset/regulator/PM/host1x/OF/platform and Tegra MIPI calibration APIs.
- DRM atomic/debugfs/panel/simple-kms, MIPI DSI core, MIPI D-PHY timing helpers.
- Local `dc.h`, `drm.h`, `dsi.h`, `mipi-phy.h`, `trace.h`.

Integration role:
- Acts as both a DRM output (`tegra_output`) and a `mipi_dsi_host`.
- Uses `tegra_dc_state_setup_clock()` to push encoder-derived PLL/divider requirements into the DC CRTC state.
- Controls DC-side `DSI_ENABLE` bit when enabling/disabling the transport.

Risks:
- `tegra_dsi_read_response()` inner copy loop appears to index `rx[j + k]` after already offsetting `rx = msg->rx_buf + j`; that likely double-applies the offset and can corrupt reads.
- `tegra_dsi_host_transfer()` powers/enables the block for each transfer and relies on FIFO reset/status clearing; error handling is timing-sensitive.
- Ganged mode assumes symmetric left-right split in multiple places.
- Several enable/disable steps recurse into `slave`; ordering bugs would affect dual-channel panels.

Study notes:
- The atomic-check path is the best place to understand the math: pixel clock -> byte clock -> bit clock -> D-PHY timing -> DC divider.
- Packet-sequence tables encode Tegra’s hardware video/command-mode scheduling and are central to scanout behavior.
