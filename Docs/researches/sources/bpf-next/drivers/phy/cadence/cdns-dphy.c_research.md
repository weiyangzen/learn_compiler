# Research: sources/bpf-next/drivers/phy/cadence/cdns-dphy.c

Source group: `group-002974-715e234932e4`
Grouped report: `Docs/researches/groups/group-002974-715e234932e4_research.md`

## `sources/bpf-next/drivers/phy/cadence/cdns-dphy.c`
- Purpose: Cadence MIPI D-PHY transmitter driver with a generic reference implementation plus a TI J721E-specific backend for PLL and readiness handling.
- Important symbols/configuration: `struct cdns_dphy_ops` is the SoC integration hook layer; `ref_dphy_ops` uses direct PMA/PCS programming while `j721e_dphy_ops` drives WIZ wrapper registers and adds lock/ready polling. `struct cdns_dphy_cfg` stores computed `pll_ipdiv`, `pll_opdiv`, `pll_fbdiv`, effective `hs_clk_rate`, and lane count.
- Core algorithms: `cdns_dphy_get_pll_cfg()` derives divider settings from `pll_ref_clk` and requested HS rate, enforcing 9.6 MHz..150 MHz reference-clock and 80 Mbps..2.5 Gbps data-lane rate bounds. `cdns_dphy_tx_get_band_ctrl()` maps the final rate into a TX band index.
- Runtime behavior: `configure()` validates MIPI D-PHY options and caches the computed PLL config; `power_on()` enables clocks, sets PSM divider near 1 MHz, selects clock-lane topology, programs PLL, writes band control, starts the TX state machine, and optionally waits for PLL lock/common ready. `power_off()` disables clocks and stops the state machine.
- Dependencies: generic PHY + MIPI D-PHY helpers, clocks, MMIO polling, platform DT matching, and optional SoC-specific wrapper logic supplied via `.data` in `of_match`.
- Integration role: exports a single PHY provider for `cdns,dphy` and `ti,j721e-dphy`. This is the TX-side counterpart to `cdns-dphy-rx.c`.
- Risks: `power_on()` returns `-EINVAL` if called before successful `configure()` or while already powered; there is no internal reconfiguration-on-the-fly path. Divider math and band selection are tightly constrained, so slightly out-of-range board clocking fails early.
- Study notes: follow `cdns_dphy_config_from_opts()` first; it is the choke point connecting generic PHY config validation to hardware-specific PLL programming.
