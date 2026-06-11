# Research: sources/bpf-next/drivers/phy/allwinner/phy-sun6i-mipi-dphy.c

Source group: `group-002972-75f519044d10`
Grouped report: `Docs/researches/groups/group-002972-75f519044d10_research.md`

## `sources/bpf-next/drivers/phy/allwinner/phy-sun6i-mipi-dphy.c`
- Purpose: Allwinner MIPI D-PHY driver for TX and, on some variants, RX mode. Supports both older A31-style analog setup and newer A100 combo-PHY PLL programming.
- Important symbols/config: `struct sun6i_dphy_variant` chooses `tx_power_on` implementation and whether RX is supported. `struct sun6i_dphy` stores regmap, reset, clocks, active `phy_configure_opts_mipi_dphy`, and a direction selected by DT property `allwinner,direction`.
- Core logic: `configure()` validates and copies MIPI D-PHY timing/lanes. `power_on()` dispatches to TX or RX setup. TX path writes timing registers, calls variant analog/PLL bring-up, enables VTT/dividers/P2S for active lanes, then enables global control. RX path computes delays from module clock and requested HS clock rate, writes hardcoded analog settings from BSP formulas, force-enables lanes, and enables global control.
- Integration role: uses `devm_regmap_init_mmio_clk()` for register access synchronized to the bus clock, registers a single PHY provider, and selects behavior based on `compatible`.
- Dependencies: generic PHY plus `phy-mipi-dphy` helpers, clocks with exclusive rate lock on `mod_clk`, reset control, regmap.
- Risks/study notes: many timing/analog values are BSP-derived and only lightly explained. RX support is variant-limited and selected via DT string parsing rather than separate compatibles, so board data must match hardware capability exactly.
