# Research: sources/bpf-next/drivers/phy/starfive/phy-jh7110-dphy-rx.c

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/starfive/phy-jh7110-dphy-rx.c`
- Purpose: JH7110 MIPI D-PHY RX driver configuring lane maps, precounters, clocks, reset, and regulator.
- Important symbols: `stf_dphy_configure()` writes fixed lane enable/swap and counter values using `info->maps`; `.power_on` enables runtime PM, regulator, sets fixed clock rates, deasserts reset.
- Dependencies/config: clocks `"cfg"`, `"ref"`, `"tx"`, reset array, regulator `"mipi_0p9"`, runtime PM.
- Integration role: generic PHY provider for a D-PHY RX consumer.
- Risks/study notes: configure path ignores `opts` contents entirely and always programs hard-coded values plus mapping data. Clock-rate changes are unchecked in power-on; failures from `clk_set_rate()` are ignored.
