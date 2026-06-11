# Research: sources/bpf-next/drivers/phy/socionext/phy-uniphier-usb3ss.c

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/socionext/phy-uniphier-usb3ss.c`
- Purpose: SS-PHY half of UniPhier USB3, programming vendor test interface parameters for various SoCs.
- Important symbols: `uniphier_u3ssphy_testio_write()` and `uniphier_u3ssphy_set_param()` manage indirect register access; generic ops mirror HS driver with `.init/.exit/.power_on/.power_off`.
- Dependencies/config: same broad clock/reset model as HS driver: `"link"`, optional `"gio"` for legacy, `"phy"`, optional `"phy-ext"`, optional `"vbus"`.
- Integration role: paired with the HS PHY driver under the same `CONFIG_PHY_UNIPHIER_USB3`.
- Risks/study notes: same structural concern as HS driver: non-legacy devices do not fetch `clk_parent_gio`/`rst_parent_gio`, but init/exit still use them unconditionally. Parameter tables are fixed in source and differ by SoC compatibility.
