# Research: sources/bpf-next/drivers/phy/amlogic/phy-meson-g12a-mipi-dphy-analog.c

Source group: `group-002973-f2e77701081f`
Grouped report: `Docs/researches/groups/group-002973-f2e77701081f_research.md`

## `sources/bpf-next/drivers/phy/amlogic/phy-meson-g12a-mipi-dphy-analog.c`
- Purpose: G12A-specific analog MIPI D-PHY driver; unlike AXG, it directly programs HHI analog registers and exposes only analog functionality.
- Important symbols: `phy_g12a_mipi_dphy_analog_power_on()` writes fixed analog tuning values into `HHI_MIPI_CNTL0..2`, then enables clock/data lanes according to `config.lanes`.
- Dependencies: syscon parent regmap, generic PHY API, MIPI D-PHY config validator. DT compatible is `"amlogic,g12a-mipi-dphy-analog"`.
- Integration role: intended as the analog child PHY for a separate controller-side MIPI D-PHY driver.
- Risks: all analog coefficients are magic constants with no comments. Invalid/default lane cases degrade to `reg = 0`; correctness depends on validator rejecting bad lane counts. No explicit power-state tracking.
- Study notes: much smaller than AXG analog driver: configure only caches validated options, power-on emits one fixed recipe plus lane mask, power-off zeros all three HHI registers.
