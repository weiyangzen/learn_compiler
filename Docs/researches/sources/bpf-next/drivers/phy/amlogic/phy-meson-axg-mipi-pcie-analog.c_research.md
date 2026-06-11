# Research: sources/bpf-next/drivers/phy/amlogic/phy-meson-axg-mipi-pcie-analog.c

Source group: `group-002973-f2e77701081f`
Grouped report: `Docs/researches/groups/group-002973-f2e77701081f_research.md`

## `sources/bpf-next/drivers/phy/amlogic/phy-meson-axg-mipi-pcie-analog.c`
- Purpose: shared AXG analog PHY block used by MIPI DSI and PCIe; this file only implements the DSI-facing analog programming path.
- Important symbols: `phy_axg_mipi_pcie_analog_priv` tracks `dsi_configured`, `dsi_enabled`, `powered`, plus cached MIPI config. `phy_dsi_analog_enable()` writes HHI syscon registers and derives `HHI_MIPI_CNTL2_CH_EN` from the requested lane count.
- Dependencies: syscon parent regmap (`syscon_node_to_regmap(parent_np)`), generic PHY API, MIPI D-PHY config validator. DT compatible is `"amlogic,axg-mipi-pcie-analog-phy"`.
- Integration role: exported as a child `"analog"` PHY for higher-level AXG MIPI/PCIe drivers. It can be configured before or after power-on; reconfiguration while powered triggers disable-delay-enable.
- Risks: PCIe side is not implemented here despite the block name. Lane-default case writes `reg = 0`, so invalid lane counts silently disable all channels after validation assumptions. Uses several undocumented magic register values.
- Study notes: bandgap and full analog enable are separated; `power_on()` always enables bandgap, and only enables DSI analog if `configure()` ran earlier.
