# Research: sources/bpf-next/drivers/phy/rockchip/phy-rockchip-inno-csidphy.c

Source group: `group-002986-e5dc94e653f9`
Grouped report: `Docs/researches/groups/group-002986-e5dc94e653f9_research.md`

## `sources/bpf-next/drivers/phy/rockchip/phy-rockchip-inno-csidphy.c`
- Purpose: multi-SoC Rockchip Innosilicon CSI DPHY receiver driver for camera input, with GRF lane control and per-SoC THS-settle/calibration programming.
- Important symbols/config: `struct dphy_drv_data` captures SoC layout differences (`pwrctl_offset`, `ths_settle_offset`, `calib_offset`, GRF fields, reset names, hsfreq tables). `struct rockchip_inno_csidphy` stores validated `phy_configure_opts_mipi_dphy` and chosen `hsfreq`. `rockchip_inno_csidphy_power_on()` performs the main analog/digital reset and lane enable sequence.
- Dependencies/integration: uses generic PHY MIPI configure flow, runtime PM, `pclk`, one or two reset lines, GRF via `rockchip,grf`, and a memory-mapped PHY register block.
- Risks/study notes: resets are acquired but not explicitly toggled in the visible code, so either hardware comes out ready or runtime PM/reset controller side effects are relied upon. Like the RX0 driver, `hsfreq == 0` is treated as failure, which may exclude valid lowest-range entries on some tables. Calibration is only enabled above 1500 Mbps and only on variants with `calib_offset`.
