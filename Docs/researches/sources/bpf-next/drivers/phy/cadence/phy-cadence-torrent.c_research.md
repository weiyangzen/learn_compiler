# Research: sources/bpf-next/drivers/phy/cadence/phy-cadence-torrent.c

Source group: `group-002975-bd814b3aed9f`
Grouped report: `Docs/researches/groups/group-002975-bd814b3aed9f_research.md`

## `sources/bpf-next/drivers/phy/cadence/phy-cadence-torrent.c`
Purpose: monolithic Linux PHY driver for Cadence Torrent SD0801/SD0805 SERDES, covering DisplayPort, PCIe, USB3, SGMII, QSGMII, USXGMII, XAUI, plus TI J721E/J7200 variants. It combines runtime PHY ops, clock-provider support, DT parsing, reset/clock sequencing, and a very large protocol/refclk/SSC register-programming database.

Important symbols/configuration: `struct cdns_torrent_phy` is the global device state; `struct cdns_torrent_inst` is per-link/per-subnode state; `struct cdns_torrent_data` and the many `cdns_torrent_vals_entry` tables are the real hardware configuration source. `CDNS_TORRENT_KEY(...)` indexes tables by refclk0/refclk1/protocol pair/SSC mode. DP has separate imperative logic (`cdns_torrent_dp_*`) for PLL choice, rate changes, lane count, power states, SSC, and voltage swing/pre-emphasis (`vltg_coeff`). Three output clocks are exported through common clock framework: derived refclk, received refclk, refclk driver mux.

Dependencies: Linux generic PHY framework, regmap/regmap-field, reset framework, common clock framework, OF child nodes and `dt-bindings/phy/phy-cadence.h`. The driver needs two MMIO regions for DP setups and one for the SERDES block, plus reset controls and one or two reference clocks.

Integration role: `probe` builds regmaps for common/lane blocks, allocates PHY instances from `phy` child nodes, parses properties like `cdns,phy-type`, `cdns,num-lanes`, `cdns,ssc-mode`, `cdns,max-bit-rate`, and registers both PHY provider and clock provider. Single-link init programs register tables in `phy_init`; multilink setups are front-loaded in `cdns_torrent_phy_configure_multilink()` before deasserting resets.

Risks: table-driven behavior is brittle; missing or mismatched `CDNS_TORRENT_KEY` entries silently skip programming because lookup returns `NULL`. DP sequencing is timing-sensitive with many polls/delays and separate behavior for 19.2/25/100 MHz refclks. Multilink mutates `phy_type` temporarily to `TYPE_PCIE_ML`; suspend/resume correctness depends on restoring it. There are many hardware-magic register constants with little abstraction, so variant extension is high-risk.

Study notes: read in this order: `probe`/DT parsing, regmap/regfield init, `phy_init` and multilink configure paths, then the DP-specific state machine (`*_set_lanes`, `*_set_rate`, `*_configure_rate`). Treat the large register arrays as firmware-like tuning data rather than general logic.
