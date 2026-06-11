# Research: sources/bpf-next/drivers/phy/rockchip/phy-rockchip-dphy-rx0.c

Source group: `group-002986-e5dc94e653f9`
Grouped report: `Docs/researches/groups/group-002986-e5dc94e653f9_research.md`

## `sources/bpf-next/drivers/phy/rockchip/phy-rockchip-dphy-rx0.c`
- Purpose: RK3399 MIPI DPHY RX0 receiver driver that configures Synopsys test interface registers based on MIPI D-PHY timing/rate and enables receive lanes through GRF.
- Important symbols/config: `struct rk_dphy` stores the selected `hsfreq` and validated `phy_configure_opts_mipi_dphy`; `rk3399_mipidphy_hsfreq_ranges[]` maps lane rate to hardware config bits; `rk3399_grf_dphy_regs[]` abstracts GRF field locations. `rk_dphy_enable()` drives the test bus programming sequence.
- Dependencies/integration: generic PHY plus `.configure` for MIPI D-PHY options, bulk clocks (`dphy-ref`, `dphy-cfg`, `grf`), and parent GRF syscon. Exports a single PHY.
- Risks/study notes: `rk_dphy_configure()` treats `hsfreq == 0` as invalid, which means the first table entry’s `cfg_bit = 0x00` is effectively unusable even though the table includes it. That makes low-end rates suspicious. Otherwise the code is cleanly table-driven and separates validation from power-on.
