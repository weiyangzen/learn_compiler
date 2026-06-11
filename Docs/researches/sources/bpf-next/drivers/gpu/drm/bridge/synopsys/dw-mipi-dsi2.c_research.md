# Research: sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-mipi-dsi2.c

Source group: `group-001620-73ff815a968c`
Grouped report: `Docs/researches/groups/group-001620-73ff815a968c_research.md`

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
