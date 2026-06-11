# Research: sources/bpf-next/drivers/phy/cadence/cdns-dphy-rx.c

Source group: `group-002974-715e234932e4`
Grouped report: `Docs/researches/groups/group-002974-715e234932e4_research.md`

## `sources/bpf-next/drivers/phy/cadence/cdns-dphy-rx.c`
- Purpose: Cadence MIPI D-PHY receiver driver implementing generic PHY `configure/validate/power_on/power_off` for RX-only use.
- Important symbols/configuration: `bands[]` maps Mbps ranges to hardware band-control indices; `cdns_dphy_rx_get_band_ctrl()` converts CSI-2 HS clock to the band index after doubling for DDR signaling. `cdns_dphy_soc_data` and `cdns_dphy_socinfo[]` encode a J721E SR1.0 reset quirk.
- Hardware flow: `cdns_dphy_rx_configure()` optionally asserts common reset through `DPHY_LANE_RESET_CMN_EN`, validates lane count 1..4, programs `DPHY_BAND_CFG`, writes mandated power-island phase values, then polls clock/data lane ready bits through ISO registers.
- Dependencies: generic PHY and MIPI D-PHY helper API, platform MMIO, runtime PM enablement, Linux SoC match API, and `readl_relaxed_poll_timeout`.
- Integration role: probe is minimal: map one resource, create one PHY, register `of_phy_simple_xlate`, and enable runtime PM. Consumers must call `configure()` before `power_on()` for correct band/state-machine setup.
- Risks: band support is discrete and capped at 2.5 Gbps effective bit rate; unsupported rates return `-EOPNOTSUPP`. Lane-ready polling is a hard dependency for successful configuration, so clocking or lane wiring issues surface as timeouts only.
- Study notes: the driver is much smaller than the TX D-PHY driver because it mostly selects a rate band and waits for hardware readiness rather than synthesizing PLL parameters.
